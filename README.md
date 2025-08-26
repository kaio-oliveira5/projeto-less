# 🖥️ Projeto LESS - EBAC

Este projeto foi desenvolvido como exercício do curso de **Front-End da EBAC**, com o objetivo de praticar o uso do **pré-processador CSS (LESS)**.

---

## 📌 Objetivos do exercício
- Converter o CSS fornecido para **LESS**.
- Utilizar:
  - ✅ Variáveis  
  - ✅ Mapas  
  - ✅ Mixins  
  - ✅ Divisão dos arquivos em múltiplos `.less`  
  - ✅ Responsividade com breakpoints  

---

## 🚀 Tecnologias
- HTML5  
- CSS3  
- LESS (`.less`)  
- Node.js + NPM (para compilação do LESS)

---

## 📂 Estrutura de pastas
src/styles/
├── variables.less # Mapas e variáveis globais (cores, espaçamentos, fontes)
├── mixins.less # Mixins reutilizáveis (ex: bordas arredondadas, flexbox)
├── global.less # Estilos globais e reset
├── header.less # Estilização do cabeçalho e navegação
├── products.less # Estilização da seção de produtos (grid responsivo)
└── main.less # Arquivo principal que importa todos os outros

yaml
Copiar
Editar

---

## 🔧 Como rodar o projeto

1. Clone este repositório:
   
   git clone https://github.com/kaio-oliveira5/projeto-less.git
   cd projeto-less
   
2. Instale as dependências:

npm install

3. Compile o LESS para CSS:

npm run less

4. Ou deixe rodando automaticamente:

npm run less:watch

5. Abra o arquivo index.html no navegador 🚀

🌐 Responsividade
Desktop → 3 ou 4 colunas de produtos

Tablet → 2 colunas

Mobile → 1 coluna

Os cards se alinham automaticamente graças ao grid auto-fit 🎉

✨ Autor
Kaio Oliveira
📚 Exercício do módulo Pré-processadores CSS (LESS) - EBAC
