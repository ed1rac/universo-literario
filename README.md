# Universo Literário — host estático de RSS

Pacote pronto para o GitHub Pages no repositório público `ed1rac/universo-literario`.

- Página planejada: https://ed1rac.github.io/universo-literario/
- RSS planejado: https://ed1rac.github.io/universo-literario/feed.xml
- O feed preserva os 55 GUIDs e os metadados recuperados da captura histórica Megafono de 31/12/2022.
- Os 55 MP3 foram copiados do acervo para `audio/`; os originais permaneceram intactos.
- A capa é `images/cover.jpg`, cópia da arte original de 1400 × 1400 px.
- `audio-mapping.csv` registra o arquivo local usado por cada enclosure. Um episódio foi copiado com nome canônico do RSS a partir de um arquivo local com nome diferente.

## Publicação

O workflow `.github/workflows/pages.yml` publica a raiz com GitHub Actions. Depois de criar o repositório, habilite Pages com a origem **GitHub Actions**. O nome do repositório precisa ser `universo-literario` para que as URLs absolutas do XML funcionem.

Este pacote ainda não foi enviado ao GitHub. A publicação tornará públicos o RSS, os 55 áudios, a capa e o e-mail de contato preservado no RSS histórico.

