<div align="center">

# InclusivaMente Matemática

### PLATAFORMA INTERATIVA E ACESSÍVEL PARA O ENSINO DE MATEMÁTICA — Solução educacional gamificada, inclusiva e acessível para estudantes neurodivergentes — Plataforma Web • 3D • AR • VR

[![Three.js](https://img.shields.io/badge/Three.js-3D-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![WebGL](https://img.shields.io/badge/WebGL-Graphics-red?style=for-the-badge)](https://www.khronos.org/webgl/)
[![WebXR](https://img.shields.io/badge/WebXR-AR%20%2F%20VR-blue?style=for-the-badge)](https://immersiveweb.dev/)
[![Vercel](https://img.shields.io/badge/Vercel-Deploy-black?style=for-the-badge&logo=vercel)](https://vercel.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?style=for-the-badge&logo=javascript)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

</div>

---

| Campo | Informações do Projeto |
| :--- | :--- |
| **Instituição** | Universidade Federal do Ceará – Campus Sobral |
| **Curso** | Engenharia da Computação |
| **Disciplinas** | Computação Gráfica (2026.1) e Engenharia de Software (2026.2) |
| **Professores** | Prof. Dr. Iális Cavalcante de Paula Junior e Prof. Dr. Evilasio Costa Junior |
| **Entrega** | Trabalho Prático 1 / Entrega 8 – Código da Aplicação e Manual de Execução |
| **Aplicação Online** | [https://inclusivamente-matematica.vercel.app/](https://inclusivamente-matematica.vercel.app/) |
| **Repositório GitHub** | [https://github.com/GuiAgapito/inclusivamente-matematica](https://github.com/GuiAgapito/inclusivamente-matematica) |

---

## Sumário

- [1. Visão Geral do Projeto](#1-visão-geral-do-projeto)
- [2. Objetivo do Projeto](#2-objetivo-do-projeto)
- [3. Acesso à Aplicação e Repositório](#3-acesso-à-aplicação-e-repositório)
- [4. Manual de Execução](#4-manual-de-execução)
- [5. Tecnologias Utilizadas](#5-tecnologias-utilizadas)
- [6. Requisitos Técnicos Atendidos](#6-requisitos-técnicos-atendidos)
- [7. Problema Abordado](#7-problema-abordado)
- [8. Solução Desenvolvida](#8-solução-desenvolvida)
- [9. Estrutura do Projeto](#9-estrutura-do-projeto)
- [10. Interatividade e Experiência do Usuário](#10-interatividade-e-experiência-do-usuário)
- [11. Arquitetura Técnica](#11-arquitetura-técnica)
- [12. Acessibilidade e Inclusão](#12-acessibilidade-e-inclusão)
- [13. Organização da Equipe](#13-organização-da-equipe)
- [14. Cronograma de Desenvolvimento](#14-cronograma-de-desenvolvimento)
- [15. Resultados Obtidos](#15-resultados-obtidos)
- [16. Considerações Finais](#16-considerações-finais)
- [17. Repositório e Disponibilização](#17-repositório-e-disponibilização)
- [18. Apresentação Visual do Projeto](#18-apresentação-visual-do-projeto)
- [19. Conclusão](#19-conclusão)

---

# 1. Visão Geral do Projeto

O projeto **InclusivaMente Matemática** consiste em uma plataforma educacional interativa desenvolvida com tecnologias de Computação Gráfica — abrangendo ambiente **3D**, **Realidade Aumentada (AR)** e **Realidade Virtual (VR / VR Box)** via **WebXR** — para auxiliar o ensino de matemática básica para estudantes neurodivergentes (como TEA, TDAH e discalculia).

A proposta busca transformar conteúdos matemáticos abstratos em experiências visuais, manipuláveis e acessíveis, utilizando recursos gráficos tridimensionais, iluminação realista, interatividade, modos imersivos de AR/VR, acessibilidade sensorial e objetos pedagógicos digitais.

A aplicação web foi desenvolvida por **Diana**, permitindo que o usuário interaja diretamente com elementos voltados ao ensino de:

- Números e contagem
- Unidade, dezena e centena
- Soma e subtração
- Multiplicação
- Divisão
- Geometria espacial
- Relações entre formas planas e sólidos geométricos

O sistema prioriza clareza visual, acessibilidade, estímulos visuais controlados e aprendizado interativo em diferentes modalidades de visualização.

---

# 2. Objetivo do Projeto

O principal objetivo do projeto é utilizar Computação Gráfica — em cenários 3D, AR e VR — como ferramenta educacional para facilitar a compreensão de conceitos matemáticos fundamentais.

Além do aspecto técnico, o projeto também possui uma finalidade social e educacional, considerando as dificuldades enfrentadas por alunos neurodivergentes em métodos tradicionais de ensino.

A proposta busca:

- Estimular o aprendizado visual, espacial e imersivo
- Tornar conceitos matemáticos mais concretos e manipuláveis
- Promover acessibilidade educacional em 3D, AR e VR (VR Box)
- Utilizar interação direta como apoio pedagógico
- Explorar recursos modernos de renderização gráfica e WebXR na web

---

# 3. Acesso à Aplicação e Repositório

- **Aplicação online (Vercel):** [https://inclusivamente-matematica.vercel.app/](https://inclusivamente-matematica.vercel.app/)
- **Repositório (GitHub):** [https://github.com/GuiAgapito/inclusivamente-matematica](https://github.com/GuiAgapito/inclusivamente-matematica)

---

# 4. Manual de Execução

Esta seção apresenta o passo a passo para executar a aplicação localmente em ambiente de desenvolvimento, gerar o build de produção, testar os modos 3D/AR/VR e utilizar os recursos interativos da plataforma.

## 4.1 Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- **Node.js** (versão 18 ou superior recomendada)
- **npm** (ou outro gerenciador de pacotes compatível, como `pnpm` ou `yarn`)
- **Git** para clonar o repositório
- Navegador moderno com suporte a **WebGL** e **WebXR** com aceleração de hardware ativada (Google Chrome, Mozilla Firefox, Microsoft Edge, Brave ou navegadores compatíveis em dispositivos móveis/headsets)
- Para testes de **AR** e **VR (VR Box)**: smartphone ou dispositivo compatível com WebXR (e suporte a ARCore/ARKit ou visor VR Box, conforme o modo utilizado)

## 4.2 Instalação e Execução Local

1. **Clone o repositório:**

   ```bash
   git clone [https://github.com/GuiAgapito/inclusivamente-matematica.git](https://github.com/GuiAgapito/inclusivamente-matematica.git)
   ```

2. **Acesse a pasta do projeto:**

   ```bash
   cd inclusivamente-matematica
   ```

3. **Instale as dependências:**

   ```bash
   npm install
   ```

4. **Inicie o servidor de desenvolvimento:**

   ```bash
   npm run dev
   ```

5. **Abra no navegador:**

   Acesse o endereço local exibido no terminal (geralmente `http://localhost:5173` ou porta indicada pelo bundler/framework).

## 4.3 Build de Produção e Visualização Local

Para gerar os arquivos otimizados de produção:

```bash
npm run build
```

Para pré-visualizar o build localmente (quando aplicável ao script do projeto):

```bash
npm run preview
```

## 4.4 Guia de Uso, Modos 3D / AR / VR e Interação

- **Seleção de módulos:** Escolha o módulo matemático desejado (Ábaco Interativo, Material Dourado, Soma e Subtração, Multiplicação, Divisão ou Geometria Espacial) pela interface da aplicação.
- **Modos 3D, AR e VR (VR Box):** Utilize os recursos disponíveis de visualização em 3D, Realidade Aumentada (AR) ou Realidade Virtual (VR / VR Box via WebXR) de acordo com o dispositivo e o contexto pedagógico.
- **Acessibilidade e conforto sensorial:** Ajuste opções como contraste, tamanho de fonte, leitura de voz (TTS) e modo de baixa estimulação conforme a necessidade do estudante.
- **Câmera (`OrbitControls`):** No modo 3D padrão, use o botão esquerdo do mouse para rotacionar a câmera, o botão direito para arrastar/panorâmica e o scroll para aproximar ou afastar (com limites configurados para evitar perda de enquadramento).
- **Manipulação de objetos (`Raycasting`):** Clique ou arraste os elementos 3D e controles pedagógicos disponíveis em cada módulo para observar alterações visuais, agrupamentos, decomposições e resultados em tempo real.

## 4.5 Solução de Problemas Comuns

- **Tela preta ou lentidão na renderização 3D:** Verifique se o WebGL está habilitado no navegador e se a aceleração gráfica por hardware está ativa nas configurações do sistema/navegador.
- **Modos AR ou VR não abrem no dispositivo:** Confirme se o navegador suporta WebXR, se as permissões de câmera/sensores foram concedidas (no caso de AR) e se o contexto está seguro (`HTTPS` ou `localhost`).
- **Falha ao carregar modelos `.glb`/`.gltf` ou texturas:** Garanta que a aplicação esteja sendo servida por um servidor local (`npm run dev` / `npm run preview`) e não aberta diretamente via protocolo `file://`, evitando bloqueios de carregamento de recursos.
- **Erros na instalação de pacotes:** Remova `node_modules` e o arquivo de lock correspondente, limpe o cache do npm (`npm cache clean --force`) e rode `npm install` novamente.

---

# 5. Tecnologias Utilizadas

| Categoria | Ferramentas e Recursos |
| :--- | :--- |
| **Computação Gráfica, 3D, AR e VR** | WebGL, WebXR Device API, Realidade Aumentada (AR), Realidade Virtual (VR / VR Box), Three.js, React Three Fiber (R3F), Blender, GLTF/GLB e Cloudflare R2 |
| **Desenvolvimento Web e Aplicação** | HTML5, CSS3, JavaScript (ES6), React, Astro.js, Tailwind CSS, Vite, Node.js, Fastify, Drizzle ORM e PostgreSQL (Neon) |
| **Recursos Gráficos e Acessibilidade** | `OrbitControls`, `Raycasting`, materiais PBR, sombras dinâmicas, iluminação composta, modelos 3D externos, diretrizes WCAG 2.1 AA, W3C XAUR, LGPD, tipografia `OpenDyslexic` e leitura em voz alta (TTS) |
| **Hospedagem** | Vercel |

---

# 6. Requisitos Técnicos Atendidos

O projeto foi desenvolvido seguindo os requisitos estabelecidos para o trabalho da disciplina.

## 6.1 Importação de Geometrias Complexas

Foram utilizados modelos 3D externos no formato `.glb`/`.gltf` para representar:

- Ábaco
- Material dourado
- Formas geométricas
- Elementos pedagógicos interativos

Todos os modelos passaram por ajustes e otimizações no Blender antes da integração ao ambiente.

## 6.2 Iluminação Composta

A aplicação utiliza um sistema de iluminação baseado em:

- `AmbientLight`
- `DirectionalLight`
- Sombras dinâmicas
- Configuração de profundidade e projeção de sombras

Isso proporciona maior percepção espacial e melhora a experiência visual do usuário.

## 6.3 Materiais e Texturas

Foram utilizados materiais texturizados e materiais baseados em física para aumentar a qualidade visual do ambiente.

O projeto também utiliza:

- Cores acessíveis
- Contraste adequado
- Elementos visuais educativos
- Texturas pedagógicas

## 6.4 Interatividade e Modos Imersivos (AR / VR)

A aplicação implementa diversos mecanismos de interação e visualização:

- Movimentação de câmera com `OrbitControls`
- Suporte a experiências em 3D, Realidade Aumentada (AR) e Realidade Virtual (VR / VR Box) via WebXR
- Seleção de objetos
- Arrastar elementos
- Interação por clique
- Manipulação de objetos matemáticos
- Visualização dinâmica das operações

---

# 7. Problema Abordado

O ensino tradicional de matemática frequentemente apresenta dificuldades para alunos neurodivergentes devido à alta abstração dos conteúdos e à baixa utilização de recursos visuais interativos.

Muitos estudantes apresentam melhor desempenho quando conseguem visualizar, manipular e experimentar conceitos matemáticos de maneira concreta.

Diante disso, o projeto propõe um ambiente acessível em 3D, AR e VR que transforma conteúdos matemáticos em experiências visuais e interativas.

---

# 8. Solução Desenvolvida

O **InclusivaMente Matemática** foi projetado como uma plataforma visual e imersiva de apoio educacional baseada em Computação Gráfica.

Cada módulo do sistema representa um conteúdo matemático específico utilizando objetos interativos em 3D, AR e VR.

O ambiente permite:

- Exploração livre do espaço 3D e experiências em AR/VR
- Manipulação de elementos matemáticos
- Associação entre números e objetos físicos
- Aprendizado por observação visual e imersão
- Interação direta com conteúdos pedagógicos

A solução combina educação, acessibilidade, imersão (AR/VR) e tecnologia gráfica em uma única experiência.

---

# 9. Estrutura do Projeto

O sistema foi dividido em módulos educacionais independentes.

## 9.1 Ábaco Interativo

Módulo responsável pelo ensino de números e contagem básica.

Funcionalidades:

- Representação visual de números
- Manipulação das peças do ábaco
- Associação entre quantidade e valor numérico
- Interação direta com os elementos

Recursos gráficos:

- Modelo 3D do ábaco
- Iluminação dinâmica
- Sombras ativas
- Materiais texturizados

---

## 9.2 Material Dourado

Módulo destinado ao ensino de:

- Unidade
- Dezena
- Centena

Elementos utilizados:

- Cubos
- Barras
- Placas

O sistema permite visualizar operações matemáticas utilizando representação física dos valores.

---

## 9.3 Soma e Subtração

Módulo voltado ao ensino de operações básicas.

Recursos implementados:

- Quadro interativo
- Sistema visual para "pedir emprestado"
- Arrastar valores
- Organização visual dos cálculos
- Espaços de resultado

Objetivo:

Facilitar a compreensão lógica das operações através de manipulação visual.

---

## 9.4 Multiplicação

Módulo que utiliza elementos gráficos e mudança de cores para representar agrupamentos e multiplicação.

Características:

- Apoio visual pedagógico
- Representação por agrupamentos
- Destaque visual das quantidades
- Interação simples e intuitiva

---

## 9.5 Divisão

Módulo interativo baseado em separação de elementos.

Recursos:

- Distribuição de objetos
- Manipulação de quantidades
- Separação visual de grupos
- Área reservada para resto da divisão

A proposta permite compreender a divisão de maneira concreta.

---

## 9.6 Geometria Espacial

Módulo voltado ao ensino de formas geométricas.

Conteúdos abordados:

- Faces
- Arestas
- Vértices
- Planificação
- Relação entre 2D e 3D

Formas implementadas:

- Cubo
- Esfera
- Cone
- Cilindro
- Pirâmide
- Paralelepípedo

Os objetos podem ser visualizados espacialmente para auxiliar no desenvolvimento da percepção geométrica.

---

# 10. Interatividade e Experiência do Usuário

A experiência do usuário foi desenvolvida priorizando simplicidade, clareza e acessibilidade.

Principais recursos:

- Navegação livre com `OrbitControls`
- Suporte a experiências em 3D, AR e VR (VR Box) via WebXR
- Limitação de movimentos excessivos da câmera
- Interface organizada por módulos
- Interações por clique
- Arrastar objetos
- Seleção visual de elementos
- Cores suaves e acessíveis
- Organização pedagógica dos conteúdos

A proposta visual busca evitar excesso de estímulos e reduzir confusão durante o uso.

---

# 11. Arquitetura Técnica

O sistema foi estruturado utilizando uma arquitetura modular em camadas desacopladas.

## Fluxo Geral

1. Inicialização do renderer WebGL (e configuração/suporte WebXR para AR/VR)
2. Criação da cena 3D
3. Configuração da câmera
4. Configuração da iluminação
5. Importação dos modelos 3D (`.glb`/`.gltf`)
6. Aplicação de materiais e texturas
7. Configuração de interatividade, acessibilidade e modos 3D/AR/VR
8. Loop de renderização

## Recursos Técnicos Implementados

- Renderização em tempo real
- Suporte a AR e VR (VR Box) via WebXR
- Carregamento de modelos GLTF/GLB
- Controle de câmera
- Sistema de iluminação dinâmica
- Sombras em tempo real
- Raycasting para interações
- Estrutura modular por conteúdo e persistência/API conforme o módulo

---

# 12. Acessibilidade e Inclusão

O projeto foi pensado considerando características importantes para estudantes neurodivergentes, alinhado às diretrizes **WCAG 2.1 AA**, **W3C XAUR** e à **LGPD**.

Foram adotadas estratégias como:

- Uso de cores suaves e modo de baixa estimulação sensorial
- Redução de poluição visual
- Organização clara das informações e tipografia acessível (`OpenDyslexic`)
- Elementos visuais grandes e interações simples
- Apoio por leitura em voz alta (TTS)
- Aprendizado baseado em manipulação e visualização concreta (3D, AR e VR)
- Feedback visual direto e não punitivo

O objetivo é tornar o ambiente confortável, intuitivo e educativo.

---

# 13. Organização da Equipe

## Ana Vitória Pinheiro Gomes

Product Owner (PO), responsável pelos módulos de multiplicação e divisão, interatividade, experiência do usuário e documentação.

## Antonio Martins Neto

Responsável pelo módulo de soma e subtração.

## Débora Monte Loiola

Designer UI/UX, responsável pelo material dourado, modelagem e recursos visuais relacionados.

## Diana Maria Melo Matos

Gerente de Projeto, responsável pelo desenvolvimento do site/aplicação web, pelos módulos de multiplicação e divisão, interatividade, experiência do usuário e documentação.

## Guilherme Agapito

Responsável pela manutenção do repositório no GitHub, organização do projeto, documentação e apresentação.

## Gustavo Paiva

Responsável pelo módulo de geometria espacial.

## João Pedro Alcântara Barbosa

Desenvolvedor Back-end e Realidade Virtual (VR).

## João Victor Barros Leitão de Carvalho Britto

Gerente de Teste (QA) Pleno e validação da aplicação.

## Joel Anderson Rodrigues

Desenvolvedor Front-end e Mobile.

## Ricardo Coimbra Bacelar Filho

Gerente de Teste (QA) Sênior, responsável pelo módulo do ábaco, iluminação, cena 3D, organização dos modelos e validação da aplicação.

---

# 14. Cronograma de Desenvolvimento

## Etapa 1 – Planejamento

- Definição da ideia
- Divisão das tarefas
- Estrutura inicial do projeto

## Etapa 2 – Base do Projeto

- Criação da cena
- Configuração da câmera
- Configuração do renderer

## Etapa 3 – Parte Gráfica

- Modelagem
- Importação de objetos
- Iluminação
- Materiais
- Texturas

## Etapa 4 – Interatividade, AR/VR e Módulos

- Raycasting
- Movimentação
- Seleção de objetos
- Lógica das operações
- Integração de recursos 3D, AR e VR

## Etapa 5 – Finalização e Qualidade

- Ajustes visuais
- Testes de qualidade (QA) e correção de bugs
- Otimizações
- Preparação da apresentação e documentação

---

# 15. Resultados Obtidos

O projeto conseguiu integrar recursos avançados de Computação Gráfica — incluindo 3D, AR e VR — com uma proposta educacional acessível.

Entre os principais resultados alcançados:

- Ambiente 3D funcional com suporte a AR e VR (VR Box)
- Interatividade completa
- Implementação de iluminação e sombras
- Modelos tridimensionais integrados
- Aplicação prática de conceitos de WebGL e WebXR
- Organização modular dos conteúdos
- Aplicação educacional com impacto social

---

# 16. Considerações Finais

O **InclusivaMente Matemática** demonstra como a Computação Gráfica pode ser utilizada além do entretenimento, atuando também como ferramenta de inclusão e apoio educacional.

O projeto permitiu aplicar conceitos técnicos da disciplina em um contexto prático e socialmente relevante, envolvendo:

- Renderização 3D, AR e VR
- Iluminação
- Materiais
- Texturas
- Interatividade
- Organização visual
- Experiência do usuário

Além do aprendizado técnico, o desenvolvimento também proporcionou experiência em:

- Trabalho em equipe
- Organização modular
- Planejamento de software e qualidade
- Desenvolvimento colaborativo
- Aplicação de tecnologia em educação

---

# 17. Repositório e Disponibilização

- **Repositório no GitHub:** [https://github.com/GuiAgapito/inclusivamente-matematica](https://github.com/GuiAgapito/inclusivamente-matematica)
- **Aplicação publicada na Vercel:** [https://inclusivamente-matematica.vercel.app/](https://inclusivamente-matematica.vercel.app/)

---

# 18. Apresentação Visual do Projeto

### Telas e Módulos da Aplicação

<p align="center">
   <img <img width="1475" height="693" alt="image" src="https://github.com/user-attachments/assets/d833932a-b311-44d6-b000-9784fe703af9" />
   <img <img width="1472" height="702" alt="image" src="https://github.com/user-attachments/assets/188e52f4-19c7-4d3c-9019-f6acc872f483" />
   <img <img width="1478" height="706" alt="image" src="https://github.com/user-attachments/assets/71c66102-a7f2-4e70-8b1d-392c7164f992" />
   <img <img width="1475" height="702" alt="image" src="https://github.com/user-attachments/assets/d442871b-1574-46f5-955e-a35995478208" />
   <img <img width="1475" height="702" alt="image" src="https://github.com/user-attachments/assets/456d0481-6e26-4bb1-8185-3b9617edbe74" />
   <img <img width="1477" height="701" alt="image" src="https://github.com/user-attachments/assets/8a42017e-bdec-4bd3-af2c-8ef54336a798" />
   <img <img width="1477" height="701" alt="image" src="https://github.com/user-attachments/assets/6985527e-b883-4ad5-a245-af49b7cb9881" />
   <img <img width="1476" height="630" alt="image" src="https://github.com/user-attachments/assets/ad87a81c-c077-4a4d-bc81-ff8901736fd1" />
   <img <img width="1477" height="702" alt="image" src="https://github.com/user-attachments/assets/a173eb80-6aa4-4f41-ade4-21a0bb6faf3a" />
   <img <img width="1470" height="487" alt="image" src="https://github.com/user-attachments/assets/e3ebd906-c0df-4af3-a941-57fe819813f8" />


</p>

### Interações, Cenas e Modos de Visualização

<p align="center">
  <img width="48%" alt="Captura de tela 2026-05-25 105633" src="https://github.com/user-attachments/assets/dea6ebcb-7456-4a5a-8663-96d7ae29a822" />
  <img width="48%" alt="Captura de tela 2026-05-25 105655" src="https://github.com/user-attachments/assets/3ca0c5e3-e05d-4cd6-ab3c-3ddf61eab0f6" />
  <img width="48%" alt="Captura de tela 2026-05-25 105719" src="https://github.com/user-attachments/assets/4c8a8f4b-35c7-45a2-a7be-d5b2aa6f6a75" />
  <img width="48%" alt="Captura de tela 2026-05-25 105757" src="https://github.com/user-attachments/assets/ffb92b35-c389-4b18-b2bb-9a150afc4809" />
  <img width="48%" alt="Captura de tela 2026-05-25 105836" src="https://github.com/user-attachments/assets/7757d7ac-b0d6-4fb2-9ad9-256fc20902c4" />
  <img width="48%" alt="Captura de tela 2026-05-25 105909" src="https://github.com/user-attachments/assets/f4bdede0-3bde-4100-88b0-7c0ae6b1bb24" />
  <img width="48%" alt="Captura de tela 2026-05-25 105922" src="https://github.com/user-attachments/assets/6ed30104-4759-428c-8f92-85f20bb24e24" />
  <img width="48%" alt="Captura de tela 2026-05-25 105930" src="https://github.com/user-attachments/assets/5c4dab1d-1dc4-4b7c-ad8a-6c49ab680ed9" />
</p>

---

# 19. Conclusão

O projeto atingiu os objetivos propostos pelas disciplinas ao desenvolver uma solução interativa em 3D, AR e VR utilizando Computação Gráfica e Engenharia de Software.

A aplicação demonstra o potencial da integração entre tecnologia, acessibilidade e educação, oferecendo uma experiência visual e interativa voltada ao ensino de matemática básica para alunos neurodivergentes.

O **InclusivaMente Matemática** representa uma aplicação prática dos conceitos estudados durante o curso, com foco em impacto educacional, qualidade gráfica, imersão e interatividade.
