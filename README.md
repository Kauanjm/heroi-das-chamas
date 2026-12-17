# 👨‍🚒 Herói das Chamas

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

Mini jogo interativo de exploração em texto desenvolvido **exclusivamente com HTML5 puro**, sem uso de CSS ou JavaScript.

---

## 🎮 Jogar Online

👉 **[Clique aqui para jogar no GitHub Pages](https://Kauanjm.github.io/heroi-das-chamas/)**

---

## 📖 Sobre o Desafio

A proposta do exercício **Casa Virtual** é construir uma experiência navegável utilizando apenas a estrutura semântica e os links (`<a>`) do HTML:

- **Ponto de partida:** A rua, em frente à casa (`index.html`).
- **Objetivo:** Assumir o papel de um bombeiro, explorar os cômodos da casa em chamas e localizar o espaço onde ainda há uma pessoa para resgatar.
- **Restrições cumpridas:**
  - Zero CSS (externo, interno ou inline).
  - Zero JavaScript.
  - Zero dicas ao jogador — apenas a localização atual e os caminhos disponíveis.

---

## 🗺️ Mapa da Casa

<details>
<summary>Clique para revelar o mapa das conexões (Contém Spoiler)</summary>

```mermaid
graph TD
    Rua["Rua (index.html)"] <-->|Porta| Sala["Sala (sala.html)"]
    Rua <-->|Janela| Cozinha["Cozinha (cozinha.html)"]
    Sala <--> Cozinha
    Sala <--> Corredor["Corredor (corredor.html)"]
    Cozinha <-->|Porta dos fundos| Quintal["Quintal (quintal.html)"]
    Quintal <-->|Porta lateral| Corredor
    Corredor <--> Banheiro["Banheiro (banheiro.html)"]
    Corredor <--> Quarto1["Primeiro Quarto (quarto-1.html)"]
    Corredor -->|Destino| Quarto2["Segundo Quarto - Vitória (quarto-2.html)"]
```

</details>

---

## 💻 Como Executar Localmente

1. Clone este repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/heroi-das-chamas-html.git](https://github.com/SEU-USUARIO/heroi-das-chamas-html.git)
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd heroi-das-chamas-html
   ```
3. Abra o arquivo `index.html` diretamente no seu navegador favorito.

---
