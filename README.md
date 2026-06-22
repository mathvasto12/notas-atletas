# 🏅 Projeto Certificação dos Atletas

Uma aplicação em JavaScript desenvolvida para calcular a média válida de atletas em uma competição de ginástica artística, desconsiderando a maior e a menor nota atribuída pelos jurados.

---

## 📌 Sobre o Projeto

O projeto foi criado como parte de um desafio prático. O objetivo é receber uma matriz de objetos contendo o **nome** de cada atleta e suas **cinco notas**, realizar a ordenação dos dados, eliminar os extremos (maior e menor valor) e calcular a média aritmética das três notas restantes.

---

## 🚀 Tecnologias Utilizadas

* **JavaScript (ES6+)**
* **Node.js** (para execução local via terminal)

---

## ⚙️ Como Funciona a Lógica

1. **Percorrimento:** O programa utiliza um laço `for` tradicional para iterar sobre a lista de atletas.
2. **Ordenação:** As notas são ordenadas de forma crescente com o método `.sort()`.
3. **Filtro:** O método `.slice(1, 4)` elimina a menor nota (primeira) e a maior nota (última).
4. **Soma e Média:** Um laço `.forEach()` realiza a soma das notas restantes, e a média é obtida dividindo o total pelo tamanho do array (`.length`).
5. **Saída:** Os resultados são exibidos de forma limpa e organizada no terminal.

---

## 💻 Como Executar o Projeto

### Pré-requisitos
Você vai precisar do [Node.js](https://nodejs.org/) instalado em sua máquina.

### Passo a Passo
1. Clone este repositório ou baixe os arquivos.
2. Abra o terminal na pasta do projeto.
3. Execute o comando abaixo para ver a mágica acontecer:

```bash
node seu_arquivo.js
