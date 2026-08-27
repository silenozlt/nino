# Nino — ícone do Agente de Vendas Nérus

Cabeça sólida em ciano, visor claro, olhos iguais com brilho, antena inclinada (o acento do "é" de Nérus).

## Arquivos
- `nino.svg` — versão principal, fundo transparente, 64×64 (escala livre)
- `nino-mono.svg` — tinta única (preto de jornal) para carimbo, fatura, e-mail
- `nino-branco.svg` — desenho branco sobre chapa ciano, para fundos escuros
- `nino-tile.svg` — com chapa de papel arredondada, para tile/launcher
- `png/nino-16..512.png` — rasterizações transparentes
- `png/nino-tile-180.png`, `png/nino-tile-512.png` — apple-touch-icon e PWA

## Cores
| Papel | Hex |
| --- | --- |
| Traço / olhos | `#201e1d` |
| Cabeça | `#0088b0` |
| Orelhas, queixo | `#004961` |
| Visor | `#f3f2f2` |

## Uso
No lugar de `https://api.dicebear.com/9.x/bottts/png?seed=nerus&size=32`:

```html
<link rel="icon" href="/nino/nino.svg" type="image/svg+xml">
<link rel="apple-touch-icon" sizes="180x180" href="/nino/png/nino-tile-180.png">
<img src="/nino/nino.svg" width="32" height="32" alt="Agente de vendas">
```

Área de respiro mínima: 1/8 da largura do ícone. Não recolorir a cabeça fora do ciano `#0088b0` (ou use `nino-mono.svg`). Abaixo de 16px, prefira `nino-mono.svg`.
