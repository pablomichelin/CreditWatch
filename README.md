<div align="center">

# ⚡️ CreditWatch

### Monitor de créditos e limites de ferramentas de IA

[![macOS](https://img.shields.io/badge/macOS-Sonoma%2014%2B%20%7C%20Sequoia-black?style=for-the-badge&logo=apple&logoColor=white)](#)
[![Baixar para macOS](https://img.shields.io/badge/Baixar_macOS-GitHub-2ea44f?style=for-the-badge&logo=github)](https://github.com/pablomichelin/CreditWatch/releases/latest)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Apoiar-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/pablomichelin)
[![Privacidade](https://img.shields.io/badge/Privacidade-100%25%20Local-blue?style=for-the-badge&logo=lock)](#)

**Acompanhe limites, créditos, saldos e resets das suas ferramentas de IA em um único app nativo para macOS.**

| Plataforma | Download |
| :--- | :--- |
| macOS | [Baixar a versão atual e ver as mudanças](https://github.com/pablomichelin/CreditWatch/releases/latest) |
| Windows | [Consultar a disponibilidade do instalador](WINDOWS.md) |

### 📱 Interface

<p align="center">
  <img src="https://raw.githubusercontent.com/pablomichelin/CreditWatch/main/assets/menubar-preview.jpg" alt="Menu Bar do CreditWatch" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/pablomichelin/CreditWatch/main/assets/settings-preview.jpg" alt="Configurações do CreditWatch" width="48%" />
</p>

</div>

---

## 🌟 O que o CreditWatch faz

- **Visão consolidada:** reúne em um único lugar limites, créditos, saldos e horários de renovação das IAs conectadas.
- **Atualização automática:** acompanha as fontes conectadas e permite atualização manual imediata.
- **Burn Rate e capacidade:** usa histórico local para estimar ritmo de consumo e risco de esgotamento quando há dados suficientes.
- **Alertas nativos:** avisa sobre cotas percentuais baixas, esgotamento e renovação sem confundir créditos, moedas ou horas com porcentagem.
- **Privacidade local:** não usa backend intermediário e não lê cookies de outros navegadores.
- **macOS nativo:** Swift, SwiftUI, AppKit e WebKit.

---

## 🤖 Ferramentas acompanhadas

| Ferramenta | Informações acompanhadas |
| :--- | :--- |
| **Cursor** | uso incluído ou pools First-party / Third-party quando expostos; On-Demand monetário explícito |
| **OpenAI Codex** | limite semanal quando explicitamente exposto e saldo de créditos |
| **ChatGPT** | cota semanal compartilhada quando publicada, além do status do plano e da sessão |
| **Claude** | sessão de 5 horas e limites semanais disponíveis em Usage |
| **Google AI Studio** | RPM, TPM e RPD realmente expostos pelo projeto/modelo |
| **Antigravity** | quotas locais via RPC, incluindo janelas semanais e de 5 horas disponíveis |
| **Grok** | pool semanal pago e Extra Usage Credits quando expostos |
| **Perplexity** | créditos do Computer por bucket ou saldo total explícito |
| **DeepSeek** | saldo preservando a moeda real, USD ou CNY |
| **OpenRouter** | créditos adquiridos, uso total e saldo disponível |
| **v0** | créditos restantes e limite quando expostos |
| **Midjourney** | Fast Time mensal e horas extras separadas quando expostas |

---

## 📦 Versões

As mudanças públicas são registradas em **GitHub Releases**. Cada versão do macOS tem notas de lançamento e um ZIP para download. A página do Windows acompanha a disponibilidade do MSI.

Enquanto a notarização Apple Developer não estiver habilitada, o ZIP é assinado ad-hoc localmente. macOS pode solicitar abertura manual na primeira execução.

---

## 🔒 Privacidade e segurança

- dados de uso e histórico ficam no Mac;
- sessões web usam o WebKit controlado pelo próprio app;
- sem backend intermediário do CreditWatch;
- sem persistência de senhas ou tokens efêmeros pelo app.

---

## ☕ Apoie o projeto

Se o CreditWatch é útil no seu dia a dia, você pode apoiar o desenvolvimento em [Buy Me a Coffee](https://buymeacoffee.com/pablomichelin).

---

## 👤 Autor

Desenvolvido por **Pablo Michelin**.  
Suporte: [pablo@systemup.inf.br](mailto:pablo@systemup.inf.br)
