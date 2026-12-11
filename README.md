<p align="center">
  <img src="assets/banner.png" alt="ERP + PDV Multiloja" width="100%">
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-Expo-0D514D?style=for-the-badge&logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0D514D?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt=".NET" src="https://img.shields.io/badge/.NET-9-0D514D?style=for-the-badge&logo=dotnet&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8-0D514D?style=for-the-badge&logo=mysql&logoColor=white">
  <img alt="Plataformas" src="https://img.shields.io/badge/Android_·_iOS_·_Web-1A7A6E?style=for-the-badge">
</p>

<h3 align="center">Sistema de gestão comercial para varejo, com ponto de venda, cadastros, estoque e relatórios.</h3>

<p align="center">
  O mesmo aplicativo roda no Android, no iOS e no navegador, conectado a uma API que atende várias lojas,<br>
  cada uma com o seu próprio banco de dados, integrada ao sistema desktop que as lojas já usam.
</p>

> [!NOTE]
> Projeto desenvolvido em ambiente profissional. O código-fonte é privado; este repositório apresenta o sistema e as decisões técnicas.
> As imagens são capturas do sistema em uma loja de demonstração, com dados de exemplo.

<br>

## Telas

<p align="center">
  <img src="assets/telas-app.png" alt="Venda, preço com limite do funcionário, pagamento e controle de estoque" width="100%">
</p>

<p align="center">
  <img src="assets/telas-gestao.png" alt="Gestão, cadastro de produto, fechamento de caixa e configurações" width="100%">
</p>

<p align="center">
  <img src="assets/telas-web.png" alt="Relatório gerencial e controle de estoque no navegador" width="100%">
</p>

<br>

## O que o sistema faz

<table>
<tr>
<td width="50%" valign="top">

### Ponto de venda
- Busca de produto por nome, código ou câmera
- Várias formas de pagamento na mesma venda
- Desconto, taxa e data de entrega
- Atacado por quantidade e promoções por período
- Preço do item com limite por funcionário
- Orçamento e PDF do pedido
- NF-e e NFC-e emitidas a partir da venda

</td>
<td width="50%" valign="top">

### Cadastros
- Clientes com endereço pelo CEP e histórico de compras
- Produtos com dados fiscais, NCM e consulta de GTIN
- Fornecedores e composição do produto
- Funcionários com as permissões do sistema desktop
- Link de convite para o primeiro acesso
- Registros desativados, nunca apagados

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Gestão
- Relatório de faturamento, lucro e ticket médio
- Estoque com alertas, histórico e ajuste
- Fechamentos de caixa com sangrias e conferência
- Auditoria de quem fez o quê
- Formas de pagamento e dados fiscais pelo app

</td>
<td width="50%" valign="top">

### Acesso e segurança
- Código da loja, usuário e senha (JWT)
- Perfis de dono, responsável e funcionário
- Sessão de 1 hora e limite de tentativas
- Senha salva no armazenamento seguro do Android
- Bloqueio de loja ou funcionário na hora

</td>
</tr>
</table>

<br>

<p align="center">
  <img src="assets/como-funciona.png" alt="Como funciona: aplicativo, API .NET 9 e banco de cada loja" width="100%">
</p>

<br>

## Stack

| Camada | Tecnologias |
|---|---|
| **Aplicativo e web** | React Native, Expo, React Native Web, TypeScript, React Navigation |
| **API** | ASP.NET Core 9, Dapper, MySqlConnector, JWT |
| **Banco de dados** | MySQL 8, um banco por loja e um banco central |
| **Documentos** | expo-print no celular e jsPDF no navegador |
| **Integrações** | ACBr (NF-e, NFC-e, GTIN), BrasilAPI (NCM), CEP, OpenStreetMap e OSRM |

## Decisões técnicas

- **Integração com o desktop existente.** O app grava nas mesmas tabelas e no mesmo formato do sistema desktop, sem criar tabelas novas.
- **Regras no servidor.** Preço, desconto, estoque e permissões são conferidos na API, não só na tela.
- **Banco por loja.** A API identifica a loja pelo token e abre a conexão certa a cada requisição.
- **Auditoria centralizada.** Um middleware registra as operações, sem repetir lógica nos endpoints.
- **Pesquisas com debounce** e finalização de venda protegida contra cliques repetidos.
- **Integrações com tempo limite**, mensagens claras e serviço alternativo quando disponível.

<br>

<p align="center">
  <sub>Desenvolvido por <a href="https://github.com/devmateusvaz">Mateus Vaz</a></sub>
</p>
