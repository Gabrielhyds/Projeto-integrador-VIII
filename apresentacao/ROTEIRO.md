# Roteiro — Sistema de Partículas (Computação Gráfica)

Abrir `apresentacao/index.html` no navegador (funciona offline). Use **F11** para tela cheia e **← / →** (ou clique) para navegar.

| # | Slide | O que falar (~1 min cada) |
|---|-------|---------------------------|
| 1 | Capa | Projeto: ESP32 lê temperatura; o front desenha um cenário em Canvas 2D que reage a ela. Foco de hoje: partículas. |
| 2 | Contexto | Três climas → três sistemas: neve, brasas, folhas. Nenhuma biblioteca gráfica. |
| 3 | O que é uma partícula | Só um objeto `{x,y,v,t,f,z}`. Mostrar `novaNeve()` — tudo é sorteado. |
| 4 | Ciclo de vida | Criar → Atualizar → Desenhar → Reciclar. Listas fixas = reaproveitamento (object pooling), sem lixo para o GC. |
| 5 | Profundidade `z` | **Demo:** clicar em "Colorir por z" — vermelho = perto (grande, rápido, opaco), azul = longe. Paralaxe sem projeção 3D. |
| 6 | Neve | Queda + `sin(f)` para balançar + vento proporcional ao frio. **Demo:** arrastar o slider. |
| 7 | Brasas | Mistura aditiva. **Demo:** alternar `lighter` ↔ `source-over` e mostrar a diferença no brilho. |
| 8 | Temperatura → partículas | Dois números 0..1 (`frio`, `calor`) definem quantas partículas aparecem. Todas se movem, só `qtd` são desenhadas. |
| 9 | Transição e `dt` | Suavização exponencial `1-(1-k)^dt`: mesma velocidade em 60/120/144 Hz; transição suave entre leituras do sensor. |
| 10 | Tudo junto | **Demo principal:** arrastar de −4 °C a 40 °C devagar — folhas somem, neve/brasas surgem gradualmente. |
| 11 | Camadas | Dois canvas: fundo (com filtro SVG de calor) e frente (partículas nítidas). |
| 12 | Fim | Resumo: estado simples × muitas instâncias × regras de movimento. Perguntas. |

## Onde está no código
Arquivo `script`, seção **5. SISTEMA DE PARTÍCULAS** (fábricas `novaNeve/novaBrasa/novaFolha`, funções `desenharNeve/desenharBrasas/desenharFolhas`) e seção **7. LAÇO DE ANIMAÇÃO** (`dt`, `suave`, transição).

## Perguntas prováveis
- **Por que não criar/apagar partículas?** Evita alocação a cada quadro e pausas do garbage collector.
- **Por que `lighter` e não `shadowBlur`?** Blur é caro por partícula; a soma aditiva dá brilho quase de graça.
- **Por que `arc(..., 0, 7)`?** 7 > 2π, fecha o círculo sem precisar escrever `Math.PI * 2`.
- **E se o FPS cair?** `dt` compensa; é limitado a 3 para não "teleportar" partículas.
