# Gerador de Mandala & Paleta

Uma página web de arquivo único (`index.html`) que desenha mandalas geométricas
em um `<canvas>` e gera paletas de cores harmônicas em tempo real. Sem
dependências, sem build: é só abrir o arquivo no navegador.

## Como usar

Abra `index.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

## Controles

| Controle | O que faz |
| --- | --- |
| **Simetria** | Número de pétalas repetidas ao redor do centro (3 a 24). |
| **Camadas** | Quantidade de anéis concêntricos que compõem a mandala (2 a 14). |
| **Complexidade** | Nível de detalhe das formas e espessura dos traços (1 a 12). |
| **Matiz base** | Cor inicial da paleta, em graus no círculo cromático (0 a 360). |
| **Harmonia** | Regra de combinação das cores: análoga, complementar, tríade, tétrade ou monocromática. |

## Ações

- **Aleatório** — sorteia novos valores para todos os controles.
- **Girar** — liga/desliga a rotação contínua da mandala.
- **Baixar PNG** — salva a arte atual como imagem.
- Clique em uma cor da paleta para copiar o código HEX.

## Tecnologia

HTML, CSS e JavaScript puro (Canvas 2D API). Todo o código está em `index.html`.
