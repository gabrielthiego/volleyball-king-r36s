# Volleyball King — port para R36S

Port em andamento para o R36S (dArkOS), feito por **Gabriel Thiego e Gaia**.

> Este repositório **não contém arquivos do jogo** (sem APK, OBB, dados, texturas ou som).
> Use a sua cópia legal do jogo. Aqui ficam só técnica, estado e ferramentas do port.

## Estado (2026-12-30)

- **Motor/origem:** Unity IL2CPP arm64 (Android)
- **Estado:** Preso numa checagem interna na abertura; controle por quadradinho aplicado
- **Próximo passo:** Aplicar e provar a abertura e o controle.

## Técnica

Roda a 30 quadros atrás da checagem; correção no host devolvendo lista vazia de verdade, sem falsificar loja.

## Padrão da dupla

- Controle completo botão por botão; exceção só documentada na ficha do jogo.
- Jogo touch sem gamepad: técnica do quadradinho (botão físico = toque no retângulo real do botão da tela).
- Select mostra/esconde a seta sem matar os botões; alavanca esquerda é o personagem.
- Desempenho: primeiro o grosso (memória/CPU), depois detalhes, por último perfume.
  Textura menor, som pré-carregado fora e o que ocupar memória sai primeiro;
  quebrou alguma coisa, volta um por vez com backup nomeado.
- Sonda em todo jogo: quadros, memória, botões e erro exato no log.
- Trava de loja/licença não se quebra nem se falsifica.

## Créditos

- Port: **Gabriel Thiego e Gaia**
- Técnicas de referência da comunidade R36S, creditadas em cada ficha quando usadas
  (ex.: Riosporteador124/Dani, Bruno Alves).
- Volleyball King pertence aos seus respectivos detentores de direitos.

## De onde veio o conhecimento

- Checagem interna desistindo rápido sem falsificar loja: trabalho da dupla; referência do Dani.
- Referências gerais: Riosporteador124 (Dani), Bruno Alves (log/atualização e ports de 2 GB), PortVerse (comunidade) e NextOS (ports de referência), creditados quando usados; o resto é estudo/trabalho próprio da dupla.
