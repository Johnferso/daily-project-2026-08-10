# ♞ Xadrez Local · Local Chess

Bilingual (PT/EN) two-player chess that runs entirely in the browser. Single `index.html`, zero dependencies, no build step. Human vs. human on the same screen.

---

## 🇧🇷 Português

Mini jogo de xadrez para 2 jogadores, feito em HTML/JS puro. Tabuleiro 8×8 com regras básicas: movimentos legais por peça, captura, turnos alternados e detecção de xeque, xeque-mate e afogamento (stalemate). Sem IA — apenas humano contra humano, local.

### Como jogar
1. Abra o `index.html` no navegador (duplo clique).
2. Clique numa peça da sua cor — os destinos legais aparecem destacados.
3. Clique no destino para mover. A vez passa automaticamente para o outro jogador.
4. Use o botão **Novo jogo** para reiniciar.
5. Alterne o idioma no canto superior com o toggle **PT / EN**.

### Recursos
- Interface bilíngue PT/EN com um clique.
- Peões promovem automaticamente para dama ao chegar na última fileira.
- Filtro de jogadas que deixariam o próprio rei em xeque.
- Painel com a vez atual e peças capturadas por cada lado.
- Estado mantido apenas em memória (sem `localStorage`/`sessionStorage`).

---

## 🇺🇸 English

Two-player mini chess written in pure HTML/JS. 8×8 board with basic rules: legal moves per piece, capture, alternating turns, and detection of check, checkmate and stalemate. No AI — human vs. human, local only.

### How to play
1. Open `index.html` in your browser (double-click).
2. Click one of your pieces — legal destinations are highlighted.
3. Click a destination to move. The turn passes to the other player automatically.
4. Press **New game** to restart.
5. Switch languages using the **PT / EN** toggle in the top corner.

### Features
- One-click bilingual PT/EN interface.
- Pawns auto-promote to queen on the last rank.
- Moves that would leave your own king in check are filtered out.
- Side panel showing whose turn it is and captured pieces per side.
- State kept in memory only (no `localStorage`/`sessionStorage`).

---

## Rodar / Run
No install needed. Just open the file:
```
index.html
```

## Licença / License
MIT — see [LICENSE](LICENSE).
