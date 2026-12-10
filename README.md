# 🍻 Lugar Comum Bar — Sistema de Comandas

Sistema web do **Lugar Comum Bar** para controlar comandas, pedidos da cozinha e do bar, pagamentos e o fechamento do caixa. Funciona direto no navegador (computador, tablet ou celular) e pode ser instalado como app no celular.

🌐 **Endereço:** [lcbar.com.br](https://lcbar.com.br)

---

## ✨ O que o sistema faz

### Telas principais
| Tela | Para que serve |
|---|---|
| 🧮 **Caixa / Comandas** | Abrir comandas, lançar produtos e fechar a conta do cliente |
| 🍳 **Cozinha** | Painel com os pedidos que a cozinha precisa preparar |
| 🍻 **Bar** | Painel com os pedidos de bebidas do bar |
| 📋 **Abertas** | Lista de todas as comandas abertas no momento |
| ⭐ **VIPs** | Clientes VIP, com crédito e saldo próprio |
| ✅ **Finalizadas** | Comandas já pagas no dia, com opção de editar e reimprimir |

### Área do administrador (🛠️ ADMIN)
| Tela | Para que serve |
|---|---|
| 📊 **Relatórios** | Vendas por período, produtos mais vendidos e participação dos funcionários |
| 🏁 **Fechamentos** | Histórico dos dias fechados, com resumo e impressão |
| 📦 **Produtos** | Cadastro de produtos com preço, destino (Bar, Cozinha ou Caixa) e estoque |
| 🏁 **Finalizar Dia** | Encerra o dia de trabalho e gera o fechamento do caixa |
| 🛡️ **Logs** | Registro de tudo o que foi feito no sistema (só para o nível mais alto) |

### Recursos
- 💳 **Formas de pagamento:** PIX, Dinheiro, Débito e Crédito
- ➗ **Divisão de conta:** divide a comanda entre várias pessoas, e cada uma paga do seu jeito
- ➕ **Ajustes na conta:** acréscimo (taxa de serviço), desconto e uso de crédito VIP
- ✏️ **Edição com histórico:** comandas finalizadas podem ser corrigidas, e o motivo fica registrado
- 🖨️ **Impressão:** comandas, recibos e fechamentos em papel de 80 mm ou 58 mm
- 🔔 **Som de aviso** quando chega um pedido novo
- 📦 **Controle de estoque** dos produtos
- 🔄 **Atualização automática:** o sistema avisa quando há uma versão nova
- 📲 **Instalável como app** no celular (PWA)

---

## 🔒 Acesso e segurança

O acesso tem duas etapas:

1. **Liberação do aparelho:** na página inicial, a pessoa desenha um padrão ligando os pontos e depois entra com e-mail e senha. O aparelho fica liberado até o fim do mês. Depois disso, pede tudo de novo.
2. **Login do sistema:** dentro do sistema, cada funcionário entra com o próprio usuário e senha.

Se alguém errar muitas vezes, o acesso fica bloqueado por alguns minutos. Um aparelho também pode ser desativado pelo responsável a qualquer momento.

---

## 🗂️ Estrutura dos arquivos

```
LCB/
├── index.html          → Página inicial: liberação do aparelho (padrão de pontos + e-mail/senha)
├── s/index.html        → O sistema completo (caixa, cozinha, bar, admin…)
├── teste.html          → Página de testes: comandas com cartão de código de barras/QR e leitura pela câmera
├── game.js             → 🎮 Surpresa escondida
├── manifest.json       → Nome, cores e ícones para instalar como app
├── service-worker.js   → Necessário para o celular oferecer "Instalar app" (não guarda cache)
└── CNAME               → Domínio lcbar.com.br
```

---

## ⚙️ Como funciona por trás

- **Site:** HTML, CSS e JavaScript puros, hospedado no **GitHub Pages**
- **Dados:** ficam numa **Planilha Google**, acessada por meio de um **Google Apps Script**
- Não precisa instalar nada no computador: é só abrir o endereço no navegador

---

## 📲 Instalar no celular

- **Android (Chrome):** abra o site, toque no menu **⋮** e escolha **Instalar app**. Dentro do sistema também existe o botão **📲 Instalar app**.
- **iPhone (Safari):** abra o site, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.

---

## 🎮 Easter egg

Tem uma surpresa escondida no sistema. Quem sabe, sabe. 😉

---

## 👤 Créditos

Criado por **SHINO** — **@CQCFODA**
