[README.md](https://github.com/user-attachments/files/35997499/README.md)
# FretLab 🎸

**Mapa interativo do braço da guitarra e do baixo.** Veja escalas e acordes em qualquer afinação, navegue pelos desenhos de cada posição ou monte um acorde casa por casa para descobrir o nome dele.

🔗 **Acesse:** https://SEU_USUARIO.github.io/fretlab/ <!-- troque pelo seu usuário do GitHub -->

> 🇬🇧 *English below.*

---

## O que dá pra fazer

### 🎼 Escala
Mostra todas as notas de uma escala ou modo no braço inteiro, com a tônica destacada. São 17 opções: pentatônicas, blues, os 7 modos gregos, menor harmônica e melódica, frígio dominante, húngara menor, tons inteiros, diminuta e cromática.

### 🎸 Acorde
Escolha entre 25 tipos de acorde, do power chord ao 7(♯9), e percorra os **desenhos por posição**. O FretLab calcula sozinho cada desenho tocável: tônica no baixo e até 4 casas de abertura. Se preferir, veja todas as notas do acorde no braço de uma vez.

### 🔍 Identificar
O braço começa vazio. Toque nas casas, uma nota por corda, e o FretLab diz **qual é o acorde**, as leituras alternativas (como `Am7` = `C6/A`), os graus e a tab. Ele reconhece inversões, acordes com baixo (`D/F#`), acordes sem 5ª e extensões até a 13ª.

### 🎛️ Voicings móveis
São 13 voicings prontos para afinações com bordão grave (estilo Periphery/djent). Dá para ver um por vez ou vários juntos, cada um com uma cor.

---

## Recursos

| | |
|---|---|
| **Instrumentos** | Guitarra de 6 e 7 cordas, baixo de 4 e 5 cordas |
| **Afinações** | Mais de 60: padrão em várias alturas, drop (até Drop E na 7 cordas), abertas, DADGAD, afinações do Converge, padrão com bordão grave (`B A D G B E`) e personalizada |
| **Transpor** | Sobe ou desce a afinação em ½ tom ou 1 tom com um clique |
| **Rótulos** | Nome da nota ou grau (1, ♭3, 5, ♭7, 9…) |
| **Cores por intervalo** | Terças, quintas e sétimas com cores diferentes |
| **Região** | Destaca só um trecho do braço (ex.: casas 5 a 8) para estudar uma posição |
| **Canhoto** | Espelha o braço |
| **Hover** | Mostra corda, casa, nota com oitava, frequência em Hz e grau |
| **Idiomas** | Português e inglês |
| **Memória** | Lembra as suas escolhas no navegador |

---

## Tecnologia

Um único arquivo `index.html`, **sem framework, sem build e sem backend**.

- **SVG** gerado em JavaScript puro para desenhar o braço
- **CSS** com tema claro e escuro automático (`light-dark()`)
- **localStorage** para guardar as preferências
- Fontes do Google Fonts (Archivo + Inter)

### Rodar localmente

```bash
git clone https://github.com/SEU_USUARIO/fretlab.git
cd fretlab
# abra o index.html no navegador, ou sirva a pasta:
python3 -m http.server 8000
```

---

## English

**FretLab** is an interactive fretboard map for guitar and bass. It has three modes:

- **Scale:** shows any scale or mode across the whole neck.
- **Chord:** browses playable chord shapes by position.
- **Identify:** you tap the frets and it names the chord, including slash chords and extensions.

It supports 6- and 7-string guitar and 4- and 5-string bass, with 60+ tunings (standard, drop, open, DADGAD, Converge-style and custom). Extras: color by interval, fret region, left-handed mode and Portuguese/English UI. It's a single HTML file with no dependencies besides fonts.

---

## Autor

Feito por **Marcelo Oliveira**, engenheiro de dados e guitarrista.

[Instagram](https://www.instagram.com/ceelomarcelo/) · [LinkedIn](https://www.linkedin.com/in/marcelo-hso/)
