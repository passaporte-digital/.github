# 🎫 Passaporte Digital de Sistemas

**Sistema de gestão e acompanhamento de manutenção de máquinas e equipamentos do Centro WEG/SENAI.**

O **Passaporte Digital** é uma plataforma web desenvolvida como projeto final do curso de Tecnologia da Informação, em parceria com o SENAI e a WEG. A solução tem como objetivo centralizar e facilitar o gerenciamento de solicitações de manutenção, proporcionando mais organização, rastreabilidade e comunicação entre alunos, professores e coordenadores.

---

## 📌 Sobre o projeto

O sistema surgiu da necessidade de criar um processo padronizado para registrar, acompanhar e gerenciar problemas relacionados às máquinas e aos equipamentos do Centro WEG/SENAI.

Por meio de uma interface intuitiva e integrada, os usuários podem registrar ocorrências, acompanhar solicitações e consultar informações dos equipamentos, enquanto os responsáveis pela manutenção podem gerenciar os atendimentos e atualizar seus respectivos status.

## ⚙️ Funcionalidades

### 👨‍🎓 Área do aluno
- Registro de solicitações de manutenção.
- Seleção do equipamento relacionado ao problema.
- Descrição da ocorrência e definição de prioridade.
- Envio de imagens e anexos.
- Acompanhamento do andamento das solicitações.

### 👨‍🏫 Área do professor/coordenador
- Visualização e gerenciamento das solicitações.
- Análise e encaminhamento de ocorrências.
- Registro de pareceres técnicos.
- Atualização do status das solicitações.
- Acompanhamento dos atendimentos.

### 🏭 Gestão de equipamentos
- Cadastro e gerenciamento de máquinas.
- Registro de informações e imagens dos equipamentos.
- Histórico de solicitações e manutenções.
- Identificação dos equipamentos por QR Code.

## 🛠️ Tecnologias utilizadas

O projeto foi desenvolvido utilizando tecnologias modernas para aplicações web, organizadas entre Front-end, Back-end e banco de dados.

| Camada | Tecnologias |
|---|---|
| Front-end | Next.js, React, TypeScript |
| Estilização | Tailwind CSS |
| Back-end | Java 21, Spring Boot |
| Segurança | Spring Security, JWT |
| Banco de dados | PostgreSQL |
| Hospedagem do banco | Neon |
| Armazenamento de imagens | Cloudinary |
| Persistência | Spring Data JPA, Hibernate |
| Testes | JUnit 5, Mockito, MockMvc |
| Documentação da API | Swagger / OpenAPI |

## 🏗️ Arquitetura

O sistema utiliza uma arquitetura de **monólito modular** no Back-end, com separação de responsabilidades e organização por módulos funcionais.

A comunicação entre Front-end e Back-end acontece por meio de uma API REST, utilizando requisições HTTP e troca de informações em JSON.

### Estrutura geral

```text
┌──────────────────────────────┐
│           FRONT-END          │
│     Next.js + React + TS     │
└──────────────┬───────────────┘
               │
             API REST
               │
┌──────────────▼───────────────┐
│           BACK-END           │
│       Java + Spring Boot     │
│                              │
│  Controllers                 │
│  Services                    │
│  Repositories                │
│  Security                    │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│         PERSISTÊNCIA         │
│       PostgreSQL / Neon      │
└──────────────────────────────┘
```

## 🔐 Segurança

A aplicação utiliza Spring Security e autenticação baseada em JWT (JSON Web Token), permitindo controlar o acesso às funcionalidades conforme o perfil do usuário.

As senhas são protegidas por meio de hash com BCrypt, e as permissões são verificadas no Back-end.

## 📁 Repositórios

- **Front-end:** interface web e interação com os usuários.
- **Back-end:** API REST, regras de negócio, autenticação e persistência dos dados.

## 👥 Equipe de desenvolvimento

Projeto desenvolvido colaborativamente pelos alunos do curso de Tecnologia da Informação.

- Gabriely Vitoria Hickmann
- Gianluca Stefanon
- Guilherme Webber
- Gustavo Nogath
- Marco Grassi 

## 🎓 Instituições

**SENAI + WEG**

Projeto desenvolvido como parte da formação técnica em Tecnologia da Informação.

**Ano:** 2026

---

<p align="center">
  <strong>Passaporte Digital de Sistemas</strong><br>
  Tecnologia, organização e eficiência na gestão da manutenção.
</p>
