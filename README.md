<h1 align="center">Synapse Quiz</h1>

<p align="center">
  Plataforma de estudo para medicina com <strong>repetição espaçada</strong>, simulados cronometrados e ranking de estudantes.
</p>

<p align="center">
  <a href="https://synapsequiz.vercel.app"><strong>Ver o app online</strong></a>
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-19-20232a?logo=react&logoColor=61dafb">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind-4-38bdf8?logo=tailwindcss&logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-6-2d3748?logo=prisma&logoColor=white">
  <img alt="Código privado" src="https://img.shields.io/badge/c%C3%B3digo-privado-red">
</p>

![Quiz diário do Synapse Quiz](img/quiz.png)

> Este repositório é só uma vitrine do projeto. O código-fonte é privado.

## O que é

O Synapse Quiz ajuda estudantes de medicina, do 1º período à preparação para a residência, a estudar com questões que voltam na hora certa. Cada resposta ajusta quando a questão aparece de novo, para fixar o conteúdo com menos esforço.

## Em números

- **Mais de 13.200 questões** com gabarito comentado, em **40 disciplinas** (1º ao 8º período + preparação para o Internato).
- **Mais de 2.030 questões com imagem** *(incluindo 1.130+ fotos e exames reais)*: fotos clínicas, radiografias, tomografias, ressonâncias, ultrassonografias, endoscopias, lâminas, peças anatômicas, ECGs e diagramas didáticos.
- **Prova oficial ENAMED 2026 (INEP):** 197 questões oficiais (aplicação regular + reaplicação), comentadas, classificadas por disciplina e com filtro dedicado.
- **Todas as questões citam a fonte** (livro-texto, diretriz oficial ou prova do INEP) que embasa a resposta.

## Principais recursos

- **Gerador de questões por PDF com IA:** envie slides de aula, apostilas ou artigos médicos em PDF (leitura local no navegador via `pdfjs-dist`) e gere baterias de questões inéditas e comentadas no estilo prova em segundos.
- **Sequência diária gamificada:** desafio diário mínimo (5 questões/dia) com progressão visual em 6 níveis (*Em repouso → Mestre da Sinapse*).
- **Repetição espaçada (SRS):** algoritmo baseado no SM-2. O acerto aumenta o intervalo de revisão e o erro faz a questão voltar no dia seguinte.
- **Quiz diário, por disciplina e por subtema:** busca rápida por disciplina ou subtema, agrupamento por período, filtro *Só questões com imagem* e filtro dedicado **ENAMED 2026 Oficial**.
- **Simulados cronometrados** por período, disciplina, subtema ou só ENAMED 2026, com histórico de tentativas, pontuação e **atalhos de teclado** (`A`–`D` / `1`–`4`, setas e `F` para marcar revisão).
- **Estatísticas e diagnóstico de pontos fracos:** evolução semanal, badges de prioridade (*Crítico* / *Atenção*), botão de 1 clique para treinar pontos fracos e **exportação em CSV**.
- **Ranking de estudantes:** pódio, pontos por acerto e constância, e filtros por faculdade e período.
- **Caderno de erros e favoritos**, **anotações por questão**, **riscar alternativas** e **atalhos de teclado** no quiz (`A`–`D` / `1`–`4`, `F` favoritar, `N` anotações, `→`/`Enter` próxima).
- **Reportar erro de gabarito** em cada questão, com painel de administração para tratar os reportes.
- **Perfil do estudante** com seleção de *Minhas disciplinas*, crachá digital, faculdade e avatar.
- **Lembretes diários via Web Push**, cadastro com verificação de e-mail, recuperação de senha e indicação de amigos.
- **PWA, SEO, AEO & GEO:** instalável no iOS, Android e desktop, tema claro/escuro editorial, `FAQPage` JSON-LD e `llms.txt` / `llms-full.txt` para motores de IA.

| Painel de estudos | Simulado |
|---|---|
| ![Painel de estudos](img/dashboard.jpg) | ![Simulado](img/simulado.jpg) |

| Login | No celular |
|---|---|
| ![Login](img/login.jpg) | <img src="img/quiz-mobile.jpg" alt="Quiz no celular" width="260"> |

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Framework | Next.js 16 (App Router) e React 19 |
| Estilo | Tailwind CSS 4, Radix UI e shadcn |
| Banco de dados | Prisma 6 com Turso (libSQL) |
| Autenticação | Cookie HTTP-only com JWT e senhas com hash |
| E-mail | Nodemailer |
| Qualidade & CI | Testes unitários (`node:test` + `tsx`), TypeScript strict e GitHub Actions |
| Deploy | Vercel |

## Performance (PageSpeed Insights)

Pontuação **100 / 100 / 100 / 100** em Performance, Acessibilidade, Boas Práticas e SEO (Mobile e Desktop):

![PageSpeed Insights 100/100/100/100](img/pagespeed.png)

## Sobre o conteúdo

O banco combina questões oficiais públicas (como o ENAMED 2026 do INEP) e questões elaboradas com IA baseadas em livros-texto e diretrizes médicas atuais. Cada questão tem um botão para reportar erros. As imagens clínicas vêm de acervos de licença livre (Wikimedia Commons, CDC, provas oficiais do INEP) ou diagramas didáticos próprios, com os autores listados na página de créditos do app.

## Licença

© 2026 Lucas Fernandes Luz. Todos os direitos reservados. As imagens e os textos deste repositório não podem ser copiados nem reutilizados sem autorização. Veja [LICENSE](LICENSE).
