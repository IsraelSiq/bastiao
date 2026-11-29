# Backup e restauração

## Escopo

O backup protege os dados que não podem ser recriados automaticamente:

- `infra/open-webui/data`: usuários, conversas, documentos enviados e índice vetorial;
- `infra/open-webui/ollama/models`: modelos locais do Ollama;
- `projetos`: checkouts e projetos locais;
- `rag`, `docs`, `roadmap`, `scripts`, `.github` e `README.md`: documentação e configuração versionada.

Não incluir chaves privadas, arquivos `.env`, caches de modelos regeneráveis,
ambientes virtuais, `.pytest_cache` ou `.ruff_cache`. Segredos devem ser
recuperados por um cofre ou procedimento administrativo separado.

## Política

- Criar backup antes de atualizar imagens, alterar Compose ou executar uma
  operação destrutiva.
- Manter ao menos um backup íntegro fora do diretório do repositório.
- Validar todos os arquivos com `sha256sum -c SHA256SUMS` imediatamente após a
  criação e antes de uma restauração.
- Manter backups datados até que uma restauração de teste seja aprovada.

O backup inicial validado em 2026-09-08 está em:

```text
/home/rael22/bastiao-backup-20260908-214936
```

## Backup externo (Google Drive)

Um backup local sozinho não protege contra falha física do host. O destino
externo escolhido é o Google Drive, acessado via `rclone` com escopo restrito
`drive.file` (o rclone só enxerga arquivos que ele mesmo cria, nunca o resto
do Drive).

### Configuração (uma vez)

```bash
sudo apt-get update && sudo apt-get install -y rclone
rclone config      # nome do remote: gdrive; tipo: drive; scope: drive.file
chmod 600 ~/.config/rclone/rclone.conf
```

Como o host é headless, a etapa `Use auto config?` deve ser respondida `n`;
o rclone imprime um comando `rclone authorize "drive" "<token>"` para rodar
em qualquer máquina com navegador (inclusive celular) e o resultado deve ser
colado de volta no prompt `config_token>` do host. `rclone.conf` contém um
token OAuth equivalente a uma credencial e deve manter permissão `600`.

### Execução

```bash
scripts/backup_externo.sh
```

O script:

- recusa-se a rodar se `rclone` não estiver instalado ou o remote `gdrive`
  não estiver configurado/acessível — nunca tenta gravar em outro lugar;
- cria um snapshot local em `~/bastiao-backup-<timestamp>/` reutilizando as
  mesmas exclusões deste documento;
- deixa de fora as cópias `infra/open-webui/data/webui.db.bak-*`, que o
  contêiner pode criar como root e que o usuário do backup não consegue ler.
  O `webui.db` ativo continua incluído em `runtime-data.tar.gz`;
- inclui `autodidata-state.tar.gz` quando encontra `~/bastiao-autodidata`
  (configurável via `AUTODIDATA_REPO`), com os itens presentes entre `state`,
  `data` e `docker-compose.yml`, sem `.env`, `workspace*` e ambientes virtuais;
- **não inclui o volume Docker do Chroma do Autodidata** (vazio na auditoria)
  nem os modelos do Ollama, reproduzíveis via `ollama pull`; o procedimento
  de backup local completo abaixo ainda inclui os modelos;
- envia o snapshot para `gdrive:bastiao-backup/<timestamp>/`, confere a
  integridade com `rclone check` e lista os backups remotos que excedem a
  retenção para revisão (5 mais recentes ficam fora da lista por padrão,
  configurável via `BACKUP_RETENTION`); não apaga nenhum backup.

`scripts/diagnostico_operacional.py` inclui a checagem "Backup remoto", que
reporta o backup mais recente em `gdrive:bastiao-backup` ou alerta se o
rclone não estiver configurado ainda.

### Agendamento

No bast, crie `~/backups` com `mkdir -p "$HOME/backups"` antes de editar o
crontab do usuário. Em um host com o cron em UTC, use:

```cron
30 4 * * * $HOME/bastiao/scripts/backup_externo.sh >> $HOME/backups/backup-externo.log 2>&1
```

O backup roda diariamente às 04:30 UTC, antes do `unattended-upgrades`
(por volta das 06:26 UTC). Um lock impede execuções simultâneas.
Os snapshots locais em `~/bastiao-backup-<timestamp>/` não têm rotação
automática (cerca de 1–2 MB por snapshot no bast). Revise e
limpe os snapshots manualmente, somente após confirmação explícita.

## Criar backup

No host, execute o procedimento abaixo a partir de um diretório de destino
com espaço suficiente. Ajuste o destino para armazenamento externo quando
disponível.

```bash
set -eu
repo="$HOME/bastiao"
backup="$HOME/bastiao-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup"

tar --exclude='infra/open-webui/data/cache' \
  --exclude='infra/open-webui/data/webui.db.bak-*' \
  -czf "$backup/runtime-data.tar.gz" -C "$repo" infra/open-webui/data
tar --exclude='infra/open-webui/ollama/cache' \
  --exclude='infra/open-webui/ollama/id_ed25519' \
  -czf "$backup/ollama-models.tar.gz" -C "$repo" infra/open-webui/ollama
tar --exclude='*/.venv' --exclude='*/.pytest_cache' --exclude='*/.ruff_cache' \
  -czf "$backup/projetos.tar.gz" -C "$repo" projetos

for path in rag scripts docs roadmap README.md .github; do
  [ -e "$repo/$path" ] &&
    tar --exclude='.git' -czf "$backup/repository-$(echo "$path" | tr / _).tar.gz" \
      -C "$repo" "$path"
done

(cd "$backup" && sha256sum *.tar.gz > SHA256SUMS && sha256sum -c SHA256SUMS)
```

## Teste de restauração sem impacto

Valide o backup e extraia uma cópia temporária; nunca extraia diretamente
sobre os dados ativos durante o teste.

```bash
set -eu
backup="$HOME/bastiao-backup-AAAAMMDD-HHMMSS"
(cd "$backup" && sha256sum -c SHA256SUMS)

restore_dir="$(mktemp -d "$HOME/bastiao-restore-test.XXXXXX")"
tar -xzf "$backup/repository-rag.tar.gz" -C "$restore_dir"
cmp -s "$restore_dir/rag/openwebui-config.json" \
  "$HOME/bastiao/rag/openwebui-config.json"
rm -rf "$restore_dir"
```

O teste é aprovado quando todos os hashes são válidos, `cmp` retorna zero e o
diretório temporário é removido. Em 2026-09-08, esse teste foi aprovado para a
documentação RAG.

## Restauração operacional

Uma restauração de `runtime-data.tar.gz` ou `ollama-models.tar.gz` substitui
dados ativos. Pare e obtenha revisão humana antes de iniciá-la.

1. Confirme hashes e extraia os arquivos para um diretório temporário.
2. Pare somente os serviços envolvidos com `docker compose stop`.
3. Renomeie o diretório ativo para uma cópia datada; não o apague.
4. Extraia o arquivo para a raiz do repositório.
5. Suba os serviços com `docker compose up -d`.
6. Confirme `docker compose ps`, o endpoint `/health`, login e coleções RAG.
7. Preserve a cópia datada até a validação funcional terminar.

Não use `docker compose down -v`, não remova volumes e não sobrescreva dados
ativos sem uma cópia reversível.
