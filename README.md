# Controle Financeiro — repositório de apps do Home Assistant

Empacota o [Controle Financeiro](https://github.com/diogocaseca/controle-financeiro)
como app (antigo “add-on”) do Home Assistant, com acesso pelo menu lateral via Ingress.

[![Abra o seu Home Assistant e adicione este repositório à loja de apps.](https://my.home-assistant.io/badges/supervisor_store.svg)](https://my.home-assistant.io/redirect/supervisor_store/?repository_url=https%3A%2F%2Fgithub.com%2Fdiogocaseca%2Fcontrole-financeiro-ha)

![Suporta aarch64][aarch64-shield]
![Suporta amd64][amd64-shield]
[![Builder](https://github.com/diogocaseca/controle-financeiro-ha/actions/workflows/builder.yaml/badge.svg)](https://github.com/diogocaseca/controle-financeiro-ha/actions/workflows/builder.yaml)

## Instalação

1. Clique no botão acima (ou, no Home Assistant: **Configurações → Apps → Loja de apps →
   ⋮ → Repositórios** e adicione a URL deste repositório).
2. Instale **Controle Financeiro** e clique em **Iniciar**. A imagem já vem pronta do
   GitHub (`ghcr.io/diogocaseca/controle-financeiro`), então é só o download.
3. Abra **Finanças** no menu lateral. Pelo menu do HA o app abre sem pedir senha (dá para mudar na opção **Exigir login**).

## Publicando uma nova versão

1. Faça commit e push no repositório do programa.
2. Em `controle_financeiro/Dockerfile`, troque `APP_COMMIT` pelo novo commit.
3. Suba `version` em `controle_financeiro/config.yaml` e anote no `CHANGELOG.md`.
4. Faça push. O workflow **Builder** constrói e publica as imagens `amd64` e `aarch64`
   com a nova versão (alguns minutos); depois disso o Home Assistant oferece a atualização.

Pull requests também rodam o build, mas sem publicar.

## Testando localmente

```bash
docker build -t controle-financeiro-ha controle_financeiro
```

Para testar no próprio HA sem publicar, comente a linha `image:` do `config.yaml`:
o Supervisor volta a construir a imagem a partir do `Dockerfile`.

## Licença

[MIT](LICENSE) © 2026 Diogo Caseca

[aarch64-shield]: https://img.shields.io/badge/aarch64-sim-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-sim-green.svg
