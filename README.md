# GeoFiber Monitor Releases

Repositório oficial destinado à distribuição de releases do **GeoFiber Monitor**.

## Objetivo

Este repositório é utilizado para disponibilizar os artefatos oficiais de atualização do produto, incluindo:
- pacotes de atualização do appliance
- manifestos consumidos pelo mecanismo de atualização automática
- arquivos versionados de cada release publicada

O repositório principal de código-fonte permanece mantido separadamente, no ambiente oficial de desenvolvimento.

## URL estável de atualização

Os appliances do GeoFiber Monitor devem utilizar a seguinte URL no painel **Atualizações**:

```text
https://github.com/kingsizestrj/Geofiber-Monitor-Releases/releases/download/stable/release-manifest.json
```

Essa URL é estável e não precisa ser alterada a cada nova versão publicada.

## Modelo de distribuição

O processo de publicação atualmente adota uma arquitetura híbrida:

- **Repositório de código**: mantido no ambiente principal de versionamento
- **Repositório de releases**: utilizado para hospedar os artefatos finais e o manifesto de atualização

Esse modelo garante separação clara entre:
- desenvolvimento de software
- distribuição operacional das releases

## Conteúdo das releases

Cada release publicada pode conter, entre outros arquivos:
- `geofiber-monitor-appliance-package.tar.gz`
- `release-manifest.json`

Adicionalmente, este repositório mantém uma referência permanente:
- release/tag `stable`
- manifesto estável utilizado pelos clientes em produção

## Diretriz operacional

Para ambientes em produção, recomenda-se:
- utilizar exclusivamente a URL estável do manifesto
- não apontar appliances para manifestos versionados manualmente
- preservar a release `stable` como referência principal do canal de atualização

## Observações

- Este repositório não deve ser utilizado como repositório principal de desenvolvimento.
- Sua finalidade é exclusivamente a distribuição controlada de releases.
- A remoção de artefatos deve considerar clientes ativos e políticas de retenção.

## GeoFiber Monitor

Canal oficial de distribuição de releases e atualizações automáticas do produto.
