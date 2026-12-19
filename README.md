# TaskFlow
### Aplicação de Organização e Gestão de Tarefas

## 1. Descrição do Projeto

O TaskFlow é um projeto desenvolvido no âmbito do curso de Técnico de Programação Fullstack.

Este projeto tem como principal finalidade criar uma aplicação de organização e gestão de tarefas, permitindo ao utilizador registar, consultar, editar, concluir e eliminar atividades de forma simples e organizada.

A aplicação pretende facilitar a gestão das tarefas do dia a dia, ajudando o utilizador a manter as suas atividades organizadas e a acompanhar o seu progresso.

## 2. Objetivos do Projeto

O principal objetivo do TaskFlow é desenvolver uma ferramenta que permita gerir tarefas de forma prática e intuitiva.

As principais funcionalidades previstas são:

- Adicionar novas tarefas.
- Consultar a lista de tarefas existentes.
- Editar as informações das tarefas.
- Concluir tarefas já realizadas.
- Eliminar tarefas que já não sejam necessárias.
- Definir prioridades para as tarefas.
- Associar datas limite às atividades.
- Identificar o estado de cada tarefa.
- Facilitar a organização das atividades diárias.

## 3. Funcionalidades da Aplicação

A aplicação TaskFlow pretende disponibilizar diferentes funcionalidades para facilitar a organização das tarefas.

### 3.1 Adicionar tarefas

O utilizador poderá adicionar novas tarefas através de um formulário, preenchendo as informações necessárias.

Cada tarefa poderá incluir:
- Título da tarefa.
- Descrição.
- Data limite.
- Prioridade.
- Estado da tarefa.

O sistema deverá verificar se o título foi preenchido antes de permitir a adição da tarefa.

### 3.2 Consultar tarefas

Será possível visualizar todas as tarefas adicionadas à aplicação, permitindo ao utilizador acompanhar as atividades que ainda precisa de realizar.

### 3.3 Editar tarefas

O utilizador poderá alterar as informações de uma tarefa sempre que necessário, como o título, a descrição, a data limite ou a prioridade.

### 3.4 Concluir tarefas

Quando uma atividade estiver terminada, o utilizador poderá alterar o seu estado para concluída.

Esta funcionalidade permitirá distinguir as tarefas realizadas das que ainda estão pendentes.

### 3.5 Eliminar tarefas

Será possível remover tarefas que já não sejam necessárias, mantendo a lista organizada.

## 4. Módulo 1 - Algoritmos e Fluxogramas

Nesta primeira etapa do projeto foram trabalhados os conceitos fundamentais de lógica de programação e organização de algoritmos.

Foram desenvolvidas as seguintes atividades:

- Criação do algoritmo para adicionar uma tarefa.
- Criação do algoritmo para concluir uma tarefa.
- Utilização de variáveis para guardar informações.
- Utilização de condições para verificar dados.
- Aplicação de estruturas de repetição quando necessário.
- Criação de um fluxograma para representar o processo de adicionar uma tarefa.
- Organização dos ficheiros e pastas do projeto.
- Criação de um repositório público no GitHub.
- Utilização do Git para controlar as versões do projeto.
- Realização de commits com mensagens descritivas.

### 4.1 Algoritmo para adicionar uma tarefa

O algoritmo permite receber o título de uma nova tarefa e verificar se a informação foi preenchida corretamente.

Caso o título esteja vazio, o utilizador deverá voltar a introduzir a informação.

Quando o título estiver válido, a tarefa poderá ser adicionada à lista.

### 4.2 Algoritmo para concluir uma tarefa

Este algoritmo permite identificar uma tarefa existente e alterar o seu estado para concluída.

Desta forma, é possível acompanhar as tarefas que já foram realizadas.

### 4.3 Fluxograma

Foi desenvolvido um fluxograma para representar visualmente as etapas necessárias para adicionar uma tarefa.

O fluxograma inclui:
- Início do processo.
- Introdução do título da tarefa.
- Verificação do preenchimento do título.
- Decisão sobre a validade da informação.
- Pedido de nova introdução caso o campo esteja vazio.
- Adição da tarefa à lista.
- Fim do processo.

## 5. Módulo 2 - HTML

Nesta etapa foram introduzidos os conhecimentos de HTML, uma linguagem utilizada para estruturar páginas Web.

O objetivo foi começar a construir a estrutura da interface do projeto TaskFlow.

Foram abordados conceitos como:

- Estrutura básica de um documento HTML.
- Utilização de elementos e etiquetas HTML.
- Organização do conteúdo através de títulos e parágrafos.
- Criação de listas.
- Utilização de formulários.
- Criação de campos de entrada de informação.
- Utilização de links e imagens.
- Organização de pastas e ficheiros.
- Utilização correta dos elementos HTML.

### 5.1 Estrutura da interface

A interface do TaskFlow deverá apresentar uma organização simples e intuitiva.

A estrutura prevista inclui:

- Cabeçalho com o nome TaskFlow.
- Área de apresentação do projeto.
- Formulário para adicionar tarefas.
- Campo para o título.
- Campo para a descrição.
- Campo para a data limite.
- Campo para selecionar a prioridade.
- Lista de tarefas.
- Indicação do estado de cada atividade.
- Botões para editar, concluir e eliminar tarefas.

### 5.2 Organização dos conteúdos

A página deverá apresentar as informações de forma clara, permitindo que o utilizador encontre facilmente as funcionalidades disponíveis.

## 6. Tecnologias e Ferramentas Utilizadas

Durante o desenvolvimento do projeto serão utilizadas diferentes ferramentas e tecnologias.

- **HTML:** utilizado para estruturar a página Web.
- **CSS:** previsto para a apresentação visual e personalização da interface.
- **JavaScript:** previsto para implementar a interação e as funcionalidades da aplicação.
- **Visual Studio Code:** editor utilizado para escrever e organizar os ficheiros.
- **Git:** ferramenta utilizada para controlar as versões do projeto.
- **GitHub:** plataforma utilizada para alojar o repositório e acompanhar o desenvolvimento.

## 7. Organização dos Ficheiros

O projeto está organizado de forma a facilitar a localização e manutenção dos seus ficheiros.

Estrutura prevista:

    taskflow/
    │
    ├── README.md
    │
    ├── algoritmos/
    │   ├── adicionar-tarefa.txt
    │   └── concluir-tarefa.txt
    │
    ├── fluxogramas/
    │   └── adicionar-tarefa.png
    │
    ├── index.html
    │
    ├── css/
    │   └── style.css
    │
    └── js/
        └── script.js

## 8. Controlo de Versões - Git e GitHub

O Git e o GitHub são utilizados para acompanhar e organizar o desenvolvimento do projeto.

O Git permite guardar as alterações realizadas nos ficheiros através de commits.

O GitHub permite alojar o projeto num repositório online, facilitando o acesso e a partilha do trabalho.

Foram utilizadas mensagens de commit para identificar as alterações realizadas, como por exemplo:

- Adiciona estrutura inicial.
- Adiciona algoritmos.
- Adiciona fluxograma.
- Atualiza documentação.
- Adiciona estrutura HTML.

## 9. Desenvolvimento Futuro

Ao longo das próximas etapas do curso, o projeto TaskFlow poderá receber novas funcionalidades e melhorias.

Entre as funcionalidades previstas encontram-se:

- Desenvolvimento de uma interface visual com CSS.
- Implementação de funcionalidades com JavaScript.
- Possibilidade de adicionar tarefas dinamicamente.
- Atualização automática do estado das tarefas.
- Organização das tarefas por prioridade.
- Melhorias na apresentação da lista de tarefas.
- Criação de uma interface mais intuitiva e acessível.

## 10. Objetivo Final

O objetivo final do projeto TaskFlow é desenvolver uma aplicação funcional de gestão de tarefas, que permita ao utilizador organizar as suas atividades de forma simples, rápida e eficiente.

Este projeto representa também uma oportunidade para aplicar os conhecimentos adquiridos ao longo do curso de Técnico de Programação Fullstack, desenvolvendo competências de lógica de programação, estruturação Web, organização de projetos e utilização de ferramentas de desenvolvimento.

---


