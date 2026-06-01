# Bravo7 - Repositórios de Sites e Landing Pages

Bem-vindo ao GitHub oficial da **Bravo7**, agência de marketing médico especializada em tráfego pago, social media, estratégia digital e desenvolvimento de sites e landing pages para profissionais e empresas da área da saúde.

Esta organização tem como objetivo centralizar, versionar e padronizar os projetos digitais desenvolvidos para clientes da Bravo7.

---

## Objetivo

Este GitHub será utilizado para armazenar e controlar versões de:

* Sites institucionais
* Landing pages
* Páginas de captura
* Projetos web de campanhas
* Templates reutilizáveis
* Assets técnicos relacionados aos projetos

O versionamento dos projetos permite maior segurança, histórico de alterações, organização entre equipes e facilidade de manutenção futura.

---

## Responsável Técnico

**Responsável técnico:** João
**Área:** Desenvolvimento Web / TI
**Atuação:** Organização, versionamento, manutenção técnica e padronização dos projetos web da Bravo7.

---

## Padrão de Nome dos Repositórios

Para manter a organização, os repositórios devem seguir um padrão claro de nomenclatura.

### Sites institucionais

```txt
site-nome-do-cliente
```

Exemplo:

```txt
site-clinica-exemplo
```

### Landing pages

```txt
lp-nome-do-cliente-campanha
```

Exemplo:

```txt
lp-dr-joao-cardiologia
```

### Projetos internos

```txt
interno-nome-do-projeto
```

Exemplo:

```txt
interno-template-landing-page
```

---

## Estrutura Recomendada dos Projetos

Sempre que possível, os projetos devem seguir uma estrutura semelhante:

```txt
/
├── assets/
│   ├── images/
│   ├── css/
│   └── js/
├── docs/
├── public/
├── src/
├── README.md
└── .gitignore
```

A estrutura pode variar conforme a tecnologia utilizada, mas cada projeto deve conter um `README.md` próprio explicando como executar, editar e publicar o projeto.

---

## Padrão de README dos Projetos

Cada repositório deve possuir um `README.md` com, no mínimo:

```md
# Nome do Projeto

Breve descrição do projeto.

## Cliente

Nome do cliente ou identificação interna.

## Tipo de Projeto

Site institucional, landing page, página de campanha, projeto interno etc.

## Tecnologias Utilizadas

- HTML
- CSS
- JavaScript
- PHP
- Laravel
- Livewire
- FilamentPHP

## Como Rodar o Projeto

Instruções básicas para executar o projeto localmente.

## Como Publicar

Instruções ou observações sobre deploy, hospedagem ou ambiente de produção.

## Responsável Técnico

João
```

---

## Padrão de Branches

Para manter o controle das alterações, recomenda-se o seguinte fluxo:

```txt
main        → versão estável / produção
develop     → versão em desenvolvimento
feature/*   → novas funcionalidades
fix/*       → correções
hotfix/*    → correções urgentes em produção
```

Exemplos:

```txt
feature/formulario-whatsapp
fix-ajuste-responsivo-mobile
hotfix-corrigir-link-campanha
```

---

## Padrão de Commits

Os commits devem ser objetivos e descrever claramente a alteração feita.

Exemplos recomendados:

```txt
feat: adiciona seção de depoimentos
fix: corrige responsividade no mobile
style: ajusta espaçamento do banner principal
content: altera textos da landing page
deploy: atualiza arquivos de produção
docs: atualiza instruções do README
```

---

## Boas Práticas

Antes de criar ou alterar um projeto, siga estas orientações:

* Não subir senhas, chaves de API ou dados sensíveis.
* Usar `.gitignore` corretamente.
* Manter o projeto organizado por pastas.
* Nomear arquivos de forma clara e padronizada.
* Documentar informações importantes no README do projeto.
* Validar responsividade em desktop, tablet e mobile.
* Revisar links, formulários e botões de WhatsApp antes da publicação.
* Manter a branch `main` sempre estável.

---

## Segurança

Informações sensíveis nunca devem ser armazenadas diretamente no repositório.

Evite versionar:

```txt
.env
configurações com senha
tokens de API
dados de clientes
backups de banco de dados
arquivos com credenciais
```

Quando necessário, utilize arquivos de exemplo, como:

```txt
.env.example
```

---

## Observações sobre Projetos Médicos

Como a Bravo7 atua com marketing médico, todo conteúdo publicado deve respeitar as orientações legais e éticas aplicáveis à comunicação médica.

Antes da publicação de páginas, campanhas ou materiais digitais, é recomendada a revisão dos textos, promessas, chamadas e provas sociais utilizadas.

---

## Manutenção

A manutenção técnica dos projetos deve ser feita de forma controlada, sempre registrando alterações por meio de commits claros.

Projetos antigos ou inativos devem ser mantidos arquivados, mas não excluídos sem validação prévia.

---

## Contato Técnico

Para dúvidas técnicas, organização dos repositórios ou manutenção dos projetos, entrar em contato com o responsável técnico:

**João**
Desenvolvimento Web / TI
