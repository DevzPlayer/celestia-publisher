# celestia-publisher

Só publica a [Celestia](https://github.com/matheussilvacydevs/celestia) no npm.
O código fica no repositório principal. Este aqui roda o workflow
`.github/workflows/publicar.yml` a cada hora (ou manualmente na aba Actions):
se a versão do `package.json` ainda não está no npm, ele compila, testa e publica.

Precisa do segredo `NPM_TOKEN` em Settings → Secrets and variables → Actions.

## APK do Cartucho (Unity)

O workflow `.github/workflows/cartucho-apk.yml` gera o APK da versão Unity do
[Cartucho](https://github.com/matheussilvacydevs/cartucho) (pasta `unity/`), porque o Actions
não roda na conta principal. A cada hora ele confere se houve commit novo em `unity/` na `main`;
se houve, gera o APK e publica nas Releases do próprio Cartucho como `unity-<commit>`.

Precisa dos segredos `CARTUCHO_TOKEN`, `UNITY_LICENSE`, `UNITY_EMAIL` e `UNITY_PASSWORD`
(detalhes no começo do workflow). Os logs deste repositório são públicos; os segredos aparecem mascarados.
