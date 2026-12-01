# Desenvolvimento de Interface: Bootstrap, JavaScript e Vue.js

Material de estudo baseado nas aulas de **Desenvolvimento de Interface** (ADS - CEUB, Profa. Kadidja Valéria), abordando a transição da manipulação tradicional do DOM com JavaScript puro para o desenvolvimento reativo e responsivo com **Bootstrap** e **Vue.js**.

---

## Sumário

1. [Visão Geral das Unidades](#1-visão-geral-das-unidades)
2. [Ecossistema Front-end: API, Biblioteca e Framework](#2-ecossistema-front-end-api-biblioteca-e-framework)
3. [JavaScript Puro vs. Vue.js (O Contador)](#3-javascript-puro-vs-vuejs-o-contador)
4. [Projeto Prático: Calculadora de Média](#4-projeto-prático-calculadora-de-média)
5. [Quadro de Decisão e Cenários Reais](#5-quadro-de-decisão-e-cenários-reais)
6. [Documentação Oficial](#6-documentação-oficial)

---

## 1. Visão Geral das Unidades

* **Unidade 6 (Calculadora de Média):** Construção de uma aplicação prática combinando HTML5 (validação nativa), Bootstrap 5 (grid responsivo e estilos) e Vue 3 (reatividade e manipulação de eventos).
* **Unidade 7 (Bibliotecas e Frameworks JavaScript):** Diferenciação entre ferramentas do ecossistema web, comparação direta entre código imperativo (DOM) e declarativo (Vue), manutenção de sistemas legados e critérios técnicos para escolha de arquitetura.

---

## 2. Ecossistema Front-end: API, Biblioteca e Framework

| Categoria | Definição | Exemplos |
| :--- | :--- | :--- |
| **API Nativa** | Recursos que já vêm embutidos no próprio navegador. | `fetch()` (requisições HTTP), Manipulação do DOM (`getElementById`). |
| **Biblioteca** | Conjunto de funções que você chama para resolver uma tarefa específica. | **React** (UI), **Chart.js** / **D3.js** (gráficos), **Day.js** / **date-fns** (datas), **Axios** (HTTP), **jQuery** (legado). |
| **Framework** | Oferece uma estrutura completa e define convenções de como construir a aplicação. | **Vue.js** (progressivo), **Angular** (completo, baseado em TypeScript). |
| **Estilização** | Ferramentas para layout e componentes visuais. | **Bootstrap** (componentes prontos e classes de grid), **Tailwind CSS** (classes utilitárias). |

---

## 3. JavaScript Puro vs. Vue.js (O Contador)

Quando uma interface cresce (tabelas, filtros, totais), atualizar cada elemento manualmente com JavaScript puro aumenta o risco de inconsistência visual. O exemplo do **Contador** ilustra a diferença de paradigma:

* **Comportamento esperado:** Inicia em `Cliques: 0` com botão azul (`btn-primary`). Contagem par = azul; contagem ímpar = verde (`btn-success`).

### Abordagem 1: JavaScript Puro (Imperativo)
Você busca o elemento, escuta o evento e **ordena passo a passo** cada alteração na tela.

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contador - JS Puro</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
</head>
<body class="container py-4">
  <button id="botao" type="button" class="btn btn-primary">
    Cliques: 0
  </button>

  <script>
    let contador = 0;
    const botao = document.getElementById('botao');

    botao.addEventListener('click', () => {
      contador++;
      const impar = contador % 2 === 1;

      // Atualização manual do DOM
      botao.textContent = 'Cliques: ' + contador;
      botao.classList.toggle('btn-success', impar);
      botao.classList.toggle('btn-primary', !impar);
    });
  </script>
</body>
</html>
```

### Abordagem 2: Vue.js (Declarativo)
Você apenas altera o estado (`contador++`). O template descreve como o texto e a classe reagem a esse estado, e o Vue atualiza o DOM automaticamente.

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contador - Vue.js</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
</head>
<body class="container py-4">
  <div id="app">
    <button 
      type="button" 
      class="btn" 
      @click="contador++"
      :class="contador % 2 === 0 ? 'btn-primary' : 'btn-success'">
      Cliques: {{ contador }}
    </button>
  </div>

  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <script>
    Vue.createApp({
      data() {
        return { contador: 0 };
      }
    }).mount('#app');
  </script>
</body>
</html>
```

---

## 4. Projeto Prático: Calculadora de Média

Aplicação que lê duas notas (de `0` a `10`), valida os campos no navegador e exibe a média formatada em português com a situação do aluno (`Aprovado` se $\ge 7,0$ ou `Em recuperação`).

### Conceitos Aplicados
* **Bootstrap Grid (`row`, `col-12 col-md-6`):** Inputs ocupam 100% da largura no celular e 50% (lado a lado) em telas médias ou maiores.
* **Diretivas Vue:**
  * `v-model.number`: Sincroniza o input com a variável numérica no estado.
  * `@submit.prevent`: Intercepta o envio do formulário sem recarregar a página.
  * `@input`: Limpa a mensagem de resultado anterior assim que o usuário altera uma nota.

### Código Completo (`index.html`)

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Calculadora de Média</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
</head>
<body>
  <main id="app" class="container py-4">
    <h1>Calculadora de Média</h1>
    <p>Informe duas notas de 0 a 10.</p>

    <form class="row g-3" @submit.prevent="calcular">
      <div class="col-12 col-md-6">
        <label for="nota1" class="form-label">Nota 1</label>
        <input id="nota1" class="form-control" type="number"
               min="0" max="10" step="any" required
               v-model.number="nota1" @input="limpar">
      </div>

      <div class="col-12 col-md-6">
        <label for="nota2" class="form-label">Nota 2</label>
        <input id="nota2" class="form-control" type="number"
               min="0" max="10" step="any" required
               v-model.number="nota2" @input="limpar">
      </div>

      <div class="col-12">
        <button type="submit" class="btn btn-primary">Calcular</button>
      </div>
    </form>

    <p class="mt-3 fw-bold" role="status">{{ resultado }}</p>
  </main>

  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <script>
    Vue.createApp({
      data() {
        return {
          nota1: '',
          nota2: '',
          resultado: ''
        };
      },
      methods: {
        limpar() {
          this.resultado = '';
        },
        calcular() {
          const media = (this.nota1 + this.nota2) / 2;
          const situacao = media >= 7 ? 'Aprovado' : 'Em recuperação';

          const valor = media.toLocaleString('pt-BR', {
            minimumFractionDigits: 1,
            maximumFractionDigits: 2
          });

          this.resultado = `Média: ${valor} — ${situacao}`;
        }
      }
    }).mount('#app');
  </script>
</body>
</html>
```

---

## 5. Quadro de Decisão e Cenários Reais

A escolha da tecnologia deve ser guiada pela necessidade do projeto:

* **Página simples com pouca interação:** HTML, CSS e JavaScript puro.
* **Site institucional rápido e responsivo (ex.: site de uma padaria):** HTML + **Bootstrap**.
* **Painel dinâmico com dados atualizados constantemente (ex.: dashboard financeiro):** **Vue** ou **React** + **Chart.js** (gráficos) + `fetch()` ou **Axios** (API).
* **Aplicação corporativa complexa com rotas e formulários extensos:** **Angular**.
* **Manutenção em sistemas legados (ex.: sistema de 2015 com jQuery):** Antes de alterar código ou atualizar bibliotecas, verifique dependências, versões instaladas e testes existentes para não quebrar plugins em produção.

---

## 6. Documentação Oficial

* [Vue.js - Quick Start](https://vuejs.org/guide/quick-start)
* [Bootstrap 5 Docs](https://getbootstrap.com/docs/5.3/)
* [React](https://react.dev)
* [Angular](https://angular.dev/overview)
* [MDN Web Docs (DOM e Fetch API)](https://developer.mozilla.org)
