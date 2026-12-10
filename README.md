# QAPlanning

> Plataforma de Inteligência Artificial para análise de requisitos, planejamento de testes e apoio à qualidade de software.

O **QAPlanning** é uma aplicação web desenvolvida com Next.js e TypeScript para apoiar profissionais de tecnologia, como QAs, Desenvolvedores, Product Owners e Analistas de Negócios durante as etapas de refinamento de requisitos e planejamento de software.

A partir de histórias de usuário, critérios de aceite ou descrições funcionais, a plataforma auxilia na geração de análises estruturadas, cenários de teste, identificação de riscos e validações de acessibilidade, contribuindo para um processo de desenvolvimento mais consistente.

**Acesse a plataforma:** https://www.qaplanning.ia.br/

## Objetivo

O QAPlanning busca reduzir a distância entre requisitos de negócio e qualidade de software, automatizando parte do trabalho de análise e planejamento para que equipes de tecnologia possam dedicar mais tempo às decisões estratégicas e à construção de produtos de qualidade.

## Funcionalidades

- Análise estruturada de requisitos.
- Geração de cenários de teste a partir de histórias de usuário e critérios de aceite.
- Identificação de riscos técnicos e pontos de atenção.
- Sugestões de validações de acessibilidade digital.
- Apoio ao refinamento de requisitos.
- Integração com modelos de Inteligência Artificial (Anthropic Claude e Google Gemini).
- Modularização por demanda: escolha quais análises executar (escopo essencial, riscos, cenários de teste e acessibilidade digital) e evite desperdício de tokens.
- Exportação do relatório de refinamento.
- Histórico de análises salvo apenas no navegador, com as 50 análises mais recentes.
- **Modo Mock**, para conhecer a plataforma sem precisar de uma chave de API.
- Interface disponível em português e inglês.
- Processamento seguro utilizando o modelo **Bring Your Own Key (BYOK)**.

## Tecnologias

O QAPlanning é construído sobre uma stack moderna baseada em JavaScript e TypeScript, utilizando uma arquitetura web com foco em desempenho, segurança e privacidade dos dados.

### Front-end

- **Next.js (App Router)** — Framework principal da aplicação, utilizando a estrutura moderna de roteamento baseada em `app/`.
- **React** — Biblioteca utilizada para construção das interfaces e componentes interativos.
- **TypeScript** — Superset do JavaScript que adiciona tipagem estática para maior segurança e manutenção do código.
- **Tailwind CSS** — Framework de estilização baseado em classes utilitárias para criação de interfaces responsivas.
- **Lucide React** — Biblioteca de ícones utilizada nos componentes da aplicação.

### Back-end e Integrações

- **Next.js API Routes** — Rotas de API utilizadas para comunicação com os serviços de Inteligência Artificial.
- **Node.js** — Ambiente de execução da aplicação.
- **Google Gen AI SDK (`@google/genai`)** — Integração oficial com os modelos Gemini.

### Modelos de Inteligência Artificial

- **Google (Gemini 2.5 Flash e Pro)** — Disponível.
- **Anthropic (Claude)** — Disponível.
- **OpenAI (GPT)** — Em homologação.

### Arquitetura e Privacidade

O QAPlanning utiliza uma arquitetura pensada para minimizar o armazenamento de dados e preservar a privacidade dos usuários.

- **Bring Your Own Key (BYOK)** — O usuário utiliza sua própria chave de API, sem armazenamento das credenciais pela plataforma. As chaves ficam criptografadas no navegador.
- **Local Storage e Session Storage** — Utilizados para manter configurações e o histórico de análises localmente no navegador, sem envio ao servidor.
- **Client-Side Anonymization** — Higienização de informações sensíveis realizada no navegador antes do envio de requisições, utilizando expressões regulares (Regex).

## Status do projeto

O projeto está em desenvolvimento contínuo. Novas funcionalidades e melhorias são implementadas com base na evolução da plataforma e no feedback de usuários e colaboradores.

---

Desenvolvido por **[Caroline Paier](https://www.carolpaier.com.br/)**.