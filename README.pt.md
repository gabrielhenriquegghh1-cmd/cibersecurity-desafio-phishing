# 🎣 Criando um Phishing com Kali Linux e SEToolkit

🌐 **[English](./README.md) | [Português](./README.pt.md)**

> Desafio de Projeto — **Formação em Cibersegurança (DIO)**
> Demonstração **educacional** de um ataque de phishing usando o *Social-Engineer Toolkit* (SET) para clonagem de uma página de login e captura de credenciais em **ambiente de laboratório controlado**.

---

## ⚠️ Aviso Legal e Ético (leia antes de tudo)

Este projeto foi desenvolvido **exclusivamente para fins educacionais**, como parte de um bootcamp de cibersegurança.

- ✅ Todos os testes foram realizados em um **laboratório isolado**, usando **contas e máquinas de teste próprias**.
- ❌ **Nunca** execute este tipo de ataque contra sites reais (Facebook, bancos, etc.) ou contra pessoas sem **autorização formal e por escrito**.
- 📜 Capturar credenciais de terceiros sem consentimento é **crime** no Brasil (Lei nº 12.737/2012 — "Lei Carolina Dieckmann" — e Lei Geral de Proteção de Dados, LGPD).

O objetivo aqui é **entender como o ataque funciona para saber se defender dele**. Segurança ofensiva só é ética quando é autorizada.

---

## 🎯 Objetivo do Projeto

Utilizar a ferramenta **SEToolkit** para:

1. Clonar uma página de login em ambiente de laboratório;
2. Hospedar essa página falsa em um servidor local;
3. Entender como as credenciais digitadas pela "vítima" (uma conta de teste) seriam capturadas;
4. **Documentar o raciocínio técnico** e, principalmente, as **formas de defesa** contra esse tipo de ataque.

> **Observação sobre a página-alvo:** o desafio original propõe clonar o Facebook. Na prática, o Facebook bloqueia ativamente a clonagem direta (veja [Decisão Técnica](#-decisão-técnica--troubleshooting)), então esta demonstração usa o template embutido do **Google** via *Credential Harvester*. A técnica e os aprendizados são exatamente os mesmos.

---

## 🧠 O que é Phishing e Engenharia Social?

**Phishing** é uma técnica de **engenharia social** em que o atacante se passa por uma entidade confiável (um site, uma empresa, um colega) para enganar a vítima e induzi-la a entregar informações sensíveis — senhas, dados bancários, códigos de autenticação.

A clonagem de página é uma das formas mais comuns:

```
┌──────────────┐        ┌─────────────────────┐        ┌───────────────┐
│    Vítima    │ ─────▶ │  Página FALSA clonada │ ─────▶ │   Atacante    │
│ (digita senha)│        │ (idêntica à original) │        │ (captura dados)│
└──────────────┘        └─────────────────────┘        └───────────────┘
        │                                                        │
        └──────────── redirecionado para o site real ───────────┘
                         (para não levantar suspeita)
```

---

## 🛠️ Ferramentas Utilizadas

| Ferramenta | Função |
|------------|--------|
| **Kali Linux** | Distribuição Linux voltada para testes de segurança |
| **SEToolkit (SET)** | Framework de engenharia social (clonagem de sites, phishing, etc.) |
| **Apache / servidor web interno do SET** | Hospedagem da página clonada |
| **Navegador (máquina de teste)** | Simula o acesso da "vítima" |

---

## 🧪 Preparação do Ambiente de Laboratório

> Toda a demonstração foi feita em rede local isolada, entre máquinas virtuais de teste.

```bash
# Atualizar o sistema
sudo apt update && sudo apt upgrade -y

# Instalar o SEToolkit (já vem no Kali, mas garante a versão mais recente)
sudo apt install set -y

# Descobrir o IP local da máquina atacante (para a página clonada)
ip addr show
```

---

## 📋 Passo a Passo da Demonstração

### 1. Iniciar o SEToolkit

```bash
sudo setoolkit
```

Aceite os termos de uso (eles reforçam o uso **autorizado** da ferramenta).

### 2. Navegar pelos menus

O SET funciona por menus numerados. O caminho usado nesta demonstração é:

| Etapa | Opção selecionada |
|-------|-------------------|
| 1 | `1) Social-Engineering Attacks` |
| 2 | `2) Website Attack Vectors` |
| 3 | `3) Credential Harvester Attack Method` |
| 4 | `1) Web Templates` *(página embutida — mais confiável que clonar)* |

> ⚠️ **Erro comum:** **não** escolha `2) Metasploit Browser Exploit Method` na etapa 3 — essa opção entrega malware, não uma página de phishing. Para captura de credenciais você precisa da **`3) Credential Harvester Attack Method`**.

### 3. Configurar o alvo

- **IP para o POST back:** o IP local da máquina Kali (atacante) — o endereço que vai receber os dados enviados. Descubra com `ip -4 addr show`.
- **Template:** escolha `2) Google` na lista de templates embutidos.

O SET serve a página falsa do Google localmente na porta 80 e aguarda os dados.

### 4. Simular o acesso da "vítima"

Na **máquina de teste** (ou na própria máquina), acesse o IP do Kali no navegador. A página de login falsa aparece praticamente idêntica à original.

Ao digitar um usuário e senha **de teste** e enviar, o SET registra os dados no terminal e redireciona o navegador para o site verdadeiro.

### 5. Observar a captura

No terminal do SET, as credenciais digitadas aparecem em tempo real:

```
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: Email=███████████████
POSSIBLE PASSWORD FIELD FOUND: Passwd=███████████████
[*] WHEN YOU'RE FINISHED, HIT CONTROL-C TO GENERATE A REPORT.
```

> ⚠️ No laboratório, **use apenas credenciais de teste / fictícias**. Nunca digite credenciais reais na página falsa — elas ficam salvas em texto puro pelo SET. Nas capturas de tela, todos os dados sensíveis (e-mails, senhas, IPs, tokens de sessão) foram **censurados**.

---

## 🧩 Decisão Técnica & Troubleshooting

**Por que não clonar o Facebook diretamente?**

Ao tentar o `2) Site Cloner` com `https://facebook.com` (e até com `https://mbasic.facebook.com`), o SET retorna:

```
[*] Error. Unable to clone this specific site. Check your internet connection.
```

A mensagem é enganosa — a conexão com a internet estava ok (`ping` e `curl -I https://www.facebook.com` funcionaram, com `HTTP/2 200`). A causa real é que o Facebook envia **proteções anti-clonagem** nos cabeçalhos da resposta HTTP:

- `x-frame-options: DENY`
- `content-security-policy: ...` (restringe onde a página pode ser carregada/incorporada)
- `cross-origin-resource-policy: same-origin`

Isso faz o cloner do SET falhar. **Decisão:** usar o **Web Template** embutido do **Google**. Ele é servido localmente, não depende de clonar um site protegido e demonstra exatamente a mesma técnica de *Credential Harvester* — que é o foco real do desafio.

> Observação: os Web Templates desta versão do SET só incluem *Java Required*, *Google* e *Twitter* (não há template do Facebook), o que também motivou a escolha do Google.

---

## 📸 Capturas de Tela

As imagens do processo estão organizadas na pasta [`/images`](./images) (todos os dados sensíveis já censurados).

| Etapa | Arquivo |
|-------|---------|
| Menu principal do SET | `images/2.png` |
| Website Attack Vectors | `images/3.png` |
| Métodos de ataque web | `images/4.png` |
| Credential Harvester → Web Templates | `images/5.png` |
| IP para o POST back | `images/6.png` |
| Clonagem / template iniciado | `images/7.png` |
| **Captura das credenciais ("WE GOT A HIT!")** | `images/8.png` |
| Página falsa vista pela "vítima" | `images/9.png` |

> **Borre/censure** qualquer dado sensível real antes de publicar. Nestas imagens, e-mails, senhas, IPs e tokens de sessão já foram tarjados.

---

## 🛡️ Como se Defender desse Ataque (a parte mais importante)

Entender o ataque serve para saber **como se proteger**:

- **Verifique sempre a URL** na barra de endereços. Páginas falsas costumam usar domínios estranhos ou IPs (ex.: `192.168.0.10` em vez de `facebook.com`).
- **Desconfie do cadeado e do HTTPS**: um site falso pode até ter HTTPS, então o cadeado sozinho não garante segurança — confira o **domínio completo**.
- **Ative a autenticação de dois fatores (2FA/MFA)**: mesmo que a senha vaze, o atacante não entra sem o segundo fator.
- **Não clique em links de e-mails/mensagens suspeitas**: digite o endereço do site manualmente.
- **Use um gerenciador de senhas**: ele não preenche a senha automaticamente em um domínio falso, o que serve de alerta.
- **Mantenha o navegador e o antivírus atualizados**: muitos filtros anti-phishing bloqueiam páginas conhecidas.
- **Treinamento e conscientização**: a maioria dos ataques explora o fator humano, não a tecnologia.

---

## 🎓 Aprendizados

Ao concluir este desafio, pude:

- Entender na prática como funciona um ataque de **clonagem de site / credential harvesting**;
- Perceber o quão **simples e convincente** um ataque de engenharia social pode ser;
- Entender por que sites grandes (como o Facebook) **resistem à clonagem** com cabeçalhos `X-Frame-Options` / CSP, e como ler esses cabeçalhos;
- Reforçar a importância das **defesas** (2FA, verificação de URL, conscientização);
- Praticar a **documentação técnica** e o uso do **Git/GitHub** para versionamento.

---

## 📚 Referências

- [Documentação do SEToolkit (TrustedSec)](https://github.com/trustedsec/social-engineer-toolkit)
- [Kali Linux — SET](https://www.kali.org/tools/set/)
- Lei nº 12.737/2012 (crimes informáticos) e Lei nº 13.709/2018 (LGPD)
- Material do curso — Formação em Cibersegurança (DIO)

---

<div align="center">

**Projeto desenvolvido para fins educacionais — Formação em Cibersegurança / DIO** 🛡️

</div>
