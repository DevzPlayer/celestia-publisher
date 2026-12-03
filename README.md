# celestia-publisher

Só publica a [Celestia](https://github.com/matheussilvacydevs/celestia) no npm.
O código fica no repositório principal. Este aqui roda o workflow
`.github/workflows/publicar.yml` a cada hora (ou manualmente na aba Actions):
se a versão do `package.json` ainda não está no npm, ele compila, testa e publica.

Precisa do segredo `NPM_TOKEN` em Settings → Secrets and variables → Actions.
