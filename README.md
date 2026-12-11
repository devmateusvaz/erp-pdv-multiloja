<p align="center">
  <img src="assets/banner.png" alt="ERP + PDV Multiloja" width="100%">
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-Expo-1E496B?style=flat-square&logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-1E496B?style=flat-square&logo=typescript&logoColor=white">
  <img alt=".NET" src="https://img.shields.io/badge/.NET-9-1E496B?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8-1E496B?style=flat-square&logo=mysql&logoColor=white">
  <img alt="Plataformas" src="https://img.shields.io/badge/Android_|_iOS_|_Web-167C80?style=flat-square">
</p>

Sistema de gestão comercial para varejo, com ponto de venda, cadastros, estoque e relatórios. O mesmo aplicativo roda no Android, no iOS e no navegador, conectado a uma API que atende várias lojas, cada uma com o seu próprio banco de dados.

> [!NOTE]
> Projeto desenvolvido em ambiente profissional. O código-fonte é privado; este repositório apresenta o sistema e as decisões técnicas.
> As imagens abaixo são capturas do sistema em uma loja de demonstração, com dados de exemplo.

## Telas

**Aplicativo**

<p align="center">
  <img src="assets/telas-app.png" alt="Telas do aplicativo: venda, alteração de preço com limite do funcionário, pagamento e controle de estoque" width="100%">
</p>

<p align="center">
  <img src="assets/telas-gestao.png" alt="Telas de gestão: menu, cadastro de produto, fechamentos de caixa e formas de pagamento" width="100%">
</p>

**Web**

<p align="center">
  <img src="assets/telas-web.png" alt="Relatório gerencial e controle de estoque na web" width="100%">
</p>

## Funcionalidades

**Ponto de venda**
- Busca de cliente por nome ou código e de produto por nome, código ou código de barras, com leitura pela câmera.
- Várias formas de pagamento na mesma venda, com acréscimo por forma, desconto, taxa e data de entrega.
- Orçamentos salvos para consulta posterior.
- Tabelas de preço por loja, preço por faixa de quantidade (atacado) e promoções por período.
- Alteração de preço do item conforme a permissão e o desconto máximo de cada funcionário: o preço só pode baixar, nunca passa do valor do produto nem fica abaixo do custo, e a API confere de novo ao gravar a venda.
- Emissão de NF-e e NFC-e a partir da venda, com liberação de produção por loja.

**Cadastros**
- Clientes com dados fiscais, endereço preenchido pelo CEP, limite de crédito, histórico de pedidos e pagamentos e distância da loja até o cliente.
- Produtos com preço, custo, unidade, estoque e dados fiscais, pesquisa de NCM e consulta oficial de GTIN na SEFAZ.
- Fornecedores e composição do produto.
- Funcionários com as mesmas permissões do sistema desktop e link de convite para o primeiro acesso.
- Campos de documento, telefone e valores com o formato de fundo, que some ao digitar.
- Registros desativados em vez de apagados, preservando o histórico.

**Gestão**
- Relatório gerencial com faturamento, vendas por dia, produtos mais vendidos e vendas por vendedor, filtro de período e exportação em PDF.
- Controle de estoque com alerta de estoque baixo, histórico de entradas e saídas e ajuste com motivo.
- Consulta dos fechamentos de caixa: total por forma de pagamento, suprimentos, sangrias e conferência.
- Auditoria de ações e acessos por filial.
- Tema, logotipo e parâmetros do PDV configuráveis por loja.
- Formas de pagamento (cadastro, acréscimo, prazo e taxa real) e configurações fiscais (certificado, NFC-e e SAT) editáveis pelo aplicativo.

**Acesso**
- Login com código da loja, usuário e senha, autenticado por JWT, com sessão de 1 hora e limite de tentativas.
- Opção de lembrar a senha no armazenamento seguro do Android e criptografada no navegador.
- Perfis de dono da rede, dono da filial e funcionário, com permissões diferentes.
- Painel central para cadastro de lojas e gestão de funcionários das filiais.

## Arquitetura

```mermaid
flowchart LR
    App["App Android / iOS"] --> API
    Web["Aplicação Web"] --> API

    subgraph API[".NET 9 Web API"]
        Auth["Autenticação JWT"] --> Endpoints["Endpoints REST"]
        Endpoints --> Auditoria["Middleware de auditoria"]
    end

    Endpoints --> Central[("Banco central")]
    Endpoints --> Loja1[("Banco da loja 1")]
    Endpoints --> LojaN[("Banco da loja N")]
    Endpoints --> Externos["SEFAZ, CEP, NCM e mapas"]
```

- **Banco por loja.** O banco central guarda as lojas e os acessos. A API identifica a loja pelo token e abre a conexão correspondente em cada requisição, isolando os dados de cada cliente.
- **Código único para três plataformas.** React Native com Expo e React Native Web. Componentes que dependem da plataforma, como calendário, leitor de código de barras e campos de seleção, têm implementações separadas para celular e navegador.
- **Auditoria centralizada.** Um middleware registra as operações relevantes, sem repetir lógica nos endpoints.

## Stack

| Camada | Tecnologias |
|---|---|
| Aplicativo e web | React Native, Expo, React Native Web, TypeScript, React Navigation |
| API | ASP.NET Core 9, Dapper, MySqlConnector, JWT, Swagger |
| Banco de dados | MySQL 8 |
| Documentos | expo-print (celular) e jsPDF (navegador) |
| Integrações | ACBr (GTIN/SEFAZ), BrasilAPI (NCM), consulta de CEP, OpenStreetMap e OSRM (rotas) |

## Decisões técnicas

- Pesquisas de cliente e produto com debounce, evitando uma requisição por tecla digitada.
- Finalização de venda protegida contra cliques repetidos.
- Validação do dígito verificador do GTIN antes da consulta à SEFAZ.
- Integração com o banco de um sistema desktop já em uso, gravando no mesmo formato e sem criar tabelas novas.
- Regras de preço, desconto e permissões validadas no servidor, não só na tela.
- Integrações externas com tempo limite, mensagens de erro claras e serviço alternativo quando disponível.
- Credenciais e strings de conexão fora do código, lidas de variáveis de ambiente.

---

<p align="center">
  <sub>Desenvolvido por <a href="https://github.com/devmateusvaz">Mateus Vaz</a></sub>
</p>
