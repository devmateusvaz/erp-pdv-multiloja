<p align="center">
  <img src="assets/banner.png" alt="ERP + PDV Multiloja" width="100%">
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-0b2421?style=for-the-badge&logo=react&logoColor=61DAFB">
  <img alt="Expo" src="https://img.shields.io/badge/Expo-0b2421?style=for-the-badge&logo=expo&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0b2421?style=for-the-badge&logo=typescript&logoColor=3178C6">
  <img alt=".NET 9" src="https://img.shields.io/badge/.NET_9-0b2421?style=for-the-badge&logo=dotnet&logoColor=A179DC">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-0b2421?style=for-the-badge&logo=mysql&logoColor=4479A1">
  <img alt="JWT" src="https://img.shields.io/badge/JWT-0b2421?style=for-the-badge&logo=jsonwebtokens&logoColor=white">
</p>

<p align="center">
  <img alt="Plataformas" src="https://img.shields.io/badge/plataformas-Android_·_iOS_·_Web-5fe3c4?style=flat-square&labelColor=0b2421">
  <img alt="Arquitetura" src="https://img.shields.io/badge/arquitetura-multi--tenant-5fe3c4?style=flat-square&labelColor=0b2421">
  <img alt="Fiscal" src="https://img.shields.io/badge/fiscal-NF--e_·_NFC--e-5fe3c4?style=flat-square&labelColor=0b2421">
</p>

<h3 align="center">Sistema de gestão comercial para varejo: ponto de venda, cadastros, estoque e relatórios.</h3>

<p align="center">
  Um aplicativo em React Native que roda no Android, no iOS e no navegador, ligado a uma API .NET 9<br>
  que atende várias lojas, cada uma com o próprio banco, integrada ao sistema desktop que elas já usam.
</p>

> [!NOTE]
> Projeto desenvolvido em ambiente profissional. O código-fonte é privado; este repositório apresenta o sistema e as decisões técnicas.
> As imagens são capturas do sistema em uma loja de demonstração, com dados de exemplo.

<br>

## `$ ./telas --app`

<p align="center">
  <img src="assets/telas-app.png" alt="Venda, preço com limite do funcionário, pagamento e controle de estoque" width="100%">
</p>

<p align="center">
  <img src="assets/telas-gestao.png" alt="Gestão, cadastro de produto, fechamento de caixa e configurações" width="100%">
</p>

## `$ ./telas --web`

<p align="center">
  <img src="assets/telas-web.png" alt="Relatório gerencial e controle de estoque no navegador" width="100%">
</p>

<br>

## `$ ls ./funcionalidades`

<table>
<tr>
<td width="50%" valign="top">

#### `pdv/`
```diff
+ Busca por nome, código ou câmera
+ Várias formas de pagamento na venda
+ Desconto, taxa e data de entrega
+ Atacado e promoções por período
+ Preço com limite por funcionário
+ Orçamento e PDF do pedido
+ NF-e e NFC-e a partir da venda
```

</td>
<td width="50%" valign="top">

#### `cadastros/`
```diff
+ Clientes com CEP e histórico
+ Produtos com NCM e consulta de GTIN
+ Fornecedores e composição
+ Funcionários com permissões do desktop
+ Link de convite para o primeiro acesso
+ Desativar em vez de apagar
```

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### `gestao/`
```diff
+ Faturamento, lucro e ticket médio
+ Estoque com alertas, histórico e ajuste
+ Fechamento de caixa e conferência
+ Auditoria de quem fez o quê
+ Formas de pagamento e dados fiscais
```

</td>
<td width="50%" valign="top">

#### `seguranca/`
```diff
+ Código da loja + usuário + senha (JWT)
+ Perfis: dono, responsável, funcionário
+ Sessão de 1 hora e limite de tentativas
+ Senha no armazenamento seguro do Android
+ Bloqueio de loja ou funcionário na hora
```

</td>
</tr>
</table>

<br>

<p align="center">
  <img src="assets/como-funciona.png" alt="Arquitetura: aplicativo React Native, API .NET 9 e um banco MySQL por loja" width="100%">
</p>

<br>

## `$ cat stack.json`

```json
{
  "app":          ["React Native", "Expo", "React Native Web", "TypeScript", "React Navigation"],
  "api":          ["ASP.NET Core 9", "Dapper", "MySqlConnector", "JWT", "Rate limiting"],
  "banco":        ["MySQL 8", "um banco por loja", "banco central de lojas"],
  "documentos":   ["expo-print (celular)", "jsPDF (navegador)"],
  "integracoes":  ["ACBr: NF-e, NFC-e e GTIN", "BrasilAPI: NCM", "CEP", "OpenStreetMap + OSRM"]
}
```

## `$ git log --decisoes`

```yaml
integracao:  grava nas mesmas tabelas e no mesmo formato do sistema desktop, sem criar tabelas novas
regras:      preço, desconto, estoque e permissões conferidos na API, não só na tela
multi-loja:  a API identifica a loja pelo token e abre a conexão certa a cada requisição
auditoria:   um middleware registra as operações, sem repetir lógica nos endpoints
pesquisa:    debounce nas buscas e venda protegida contra clique repetido
externos:    tempo limite, mensagem clara e serviço alternativo quando disponível
```

<br>

<p align="center">
  <sub>Desenvolvido por <a href="https://github.com/devmateusvaz">Mateus Vaz</a></sub>
</p>
