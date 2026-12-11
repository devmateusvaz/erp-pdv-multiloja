<p align="center">
  <img src="assets/banner.png" alt="ERP + PDV Multiloja" width="100%">
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-0b2421?style=for-the-badge&logo=react&logoColor=61DAFB">
  <img alt="Expo" src="https://img.shields.io/badge/Expo-0b2421?style=for-the-badge&logo=expo&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0b2421?style=for-the-badge&logo=typescript&logoColor=3178C6">
  <img alt=".NET 9" src="https://img.shields.io/badge/.NET_9-0b2421?style=for-the-badge&logo=dotnet&logoColor=A179DC">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-0b2421?style=for-the-badge&logo=mysql&logoColor=4479A1">
</p>

<p align="center">
  Sistema de gestão para lojas de varejo, com ponto de venda, cadastros, estoque e relatórios.<br>
  O app roda no Android, no iOS e no navegador e conversa com uma API em .NET 9 que atende várias lojas,<br>
  cada uma com o seu banco MySQL, usando as mesmas tabelas do sistema desktop que elas já tinham.
</p>

> [!NOTE]
> O código é privado, por isso aqui ficam só as telas e um resumo do projeto. As imagens são de uma loja de teste, com dados de exemplo.

<h2 align="center">Telas</h2>

<p align="center">
  <img src="assets/telas-app.png" alt="Venda, preço com limite do funcionário, pagamento e controle de estoque" width="100%">
</p>

<p align="center">
  <img src="assets/telas-gestao.png" alt="Gestão, cadastro de produto, fechamento de caixa e configurações" width="100%">
</p>

<p align="center">
  <img src="assets/telas-web.png" alt="Relatório gerencial e controle de estoque no navegador" width="100%">
</p>

<h2 align="center">Funcionalidades</h2>

<table>
<tr>
<td width="50%" valign="top">

### Venda

- Busca por nome, código ou câmera
- Mais de uma forma de pagamento na mesma venda
- Desconto, taxa e data de entrega
- Preço de atacado e promoções
- Limite de preço e desconto por funcionário
- Orçamento e PDF do pedido
- NF-e e NFC-e a partir da venda

</td>
<td width="50%" valign="top">

### Cadastros

- Clientes com busca de CEP e histórico
- Produtos com NCM e consulta de GTIN
- Fornecedores
- Funcionários com as permissões do desktop
- Link de convite para o primeiro acesso

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Gestão

- Faturamento, lucro e ticket médio
- Estoque com alertas, histórico e ajuste
- Fechamento e conferência de caixa
- Registro de quem fez cada alteração
- Formas de pagamento e dados fiscais

</td>
<td width="50%" valign="top">

### Acesso

- Login com código da loja, usuário e senha (JWT)
- Perfis de dono, responsável e funcionário
- Sessão de 1 hora e limite de tentativas
- Loja ou funcionário pode ser bloqueado na hora

</td>
</tr>
</table>

<h2 align="center">Como funciona</h2>

<p align="center">
  <img src="assets/como-funciona.png" alt="Aplicativo React Native, API .NET 9 e um banco MySQL por loja" width="100%">
</p>

<div align="center">

| Parte | Tecnologias |
|:--|:--|
| **App** | React Native, Expo, React Native Web, TypeScript, React Navigation |
| **API** | ASP.NET Core 9, Dapper, MySqlConnector, JWT |
| **Banco** | MySQL 8, um banco por loja |
| **PDF** | expo-print no celular, jsPDF no navegador |
| **Integrações** | ACBr (NF-e, NFC-e e GTIN), BrasilAPI (NCM), CEP, OpenStreetMap |

</div>

<h2 align="center">Algumas decisões</h2>

- A API grava nas mesmas tabelas do sistema desktop, sem criar tabelas novas, para os dois funcionarem juntos.
- Preço, desconto, estoque e permissões são conferidos na API, não só na tela do app.
- A loja vem no token, e a API abre a conexão com o banco dela em cada requisição.
- As alterações ficam registradas por um middleware, sem repetir código em cada endpoint.
- Os serviços externos têm tempo limite e, quando possível, uma alternativa se um deles cair.

<br>

<p align="center">
  <sub>Feito por <a href="https://github.com/devmateusvaz">Mateus Vaz</a></sub>
</p>
