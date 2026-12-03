![Alberto Matheus Madureira](assets/banner.png)

## Oi, eu sou o Alberto! 👋

Sou técnico de TI aqui de Belém do Pará e sou apaixonado por entender como as coisas funcionam por dentro (e por que elas quebram rs). Comecei no atendimento ao público, passei quase 6 anos cuidando da TI de uma organização social e hoje estou mergulhando no mundo da inteligência artificial.

- 🔭 Atualmente estou construindo o **[Orka](https://github.com/mathhMadureira/orka)**, uma ferramenta que protege agentes de IA
- 🌱 Estou aprendendo **Linux, redes, cibersegurança e IA** (Cisco e Oracle)
- 🎓 Curso **Ciência da Computação** na Estácio e em 2027 começo o **Técnico em Administração** no IFPA
- 💼 Tenho experiência com suporte técnico, redes, pfSense, Zabbix e WordPress
- 🎯 Meu objetivo é trabalhar com **engenharia de IA e segurança**
- 📫 Fale comigo: **matteusmadureira010197@gmail.com**

## 🛠️ Tecnologias

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,ts,linux,git,github,windows,wordpress&theme=dark" alt="Tecnologias" />
</p>

## 📊 Estatísticas

<p align="left">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=mathhMadureira&show_icons=true&theme=tokyonight&hide_border=true&locale=pt-br" alt="Estatísticas do GitHub" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mathhMadureira&layout=compact&theme=tokyonight&hide_border=true&locale=pt-br" alt="Linguagens mais usadas" />
</p>

## 🚀 Projetos

### [orka](https://github.com/mathhMadureira/orka)

Agentes de IA às vezes entram em loop repetindo uma chamada que falhou, gastam dinheiro sem pedir ou executam ações que não têm volta, como apagar dados. O Orka fica entre o agente e essas ações.

Com um decorator (`@orka.guard`), cada chamada do agente passa por uma sequência de checagens antes de ser executada:

- **Loop:** se o agente repete a mesma ação que falhou, a execução é cortada.
- **Gasto:** cada execução tem um limite de custo. Passou do limite, para.
- **Regras:** ações podem ser bloqueadas por tipo de tarefa, domínio ou nível de risco.
- **Aprovação humana:** ações de alto risco ficam esperando alguém aprovar.
- **Registro:** tudo vai para um log encadeado com SHA-256, então dá para provar que nada foi alterado depois.

Um painel mostra em tempo real cada execução e quanto dinheiro foi economizado com os loops e gastos que o Orka barrou. Os SDKs em Python e TypeScript são abertos (licença MIT) e funcionam com LangChain, CrewAI, AutoGen, OpenAI e MCP.

```bash
pip install orkaia
```

Site: [orka.ia.br](https://orka.ia.br)

### [baleias](https://github.com/mathhMadureira/baleias)

Um laboratório para responder uma pergunta: copiar as operações das maiores carteiras da Hyperliquid dá lucro depois dos custos e do atraso real de quem recebe o alerta?

O que eu quis evitar aqui foi me enganar com os próprios resultados. Por isso:

- As regras do teste foram escritas antes de ver qualquer dado ([PROTOCOLO.md](https://github.com/mathhMadureira/baleias/blob/master/PROTOCOLO.md)), incluindo o critério para desistir da hipótese.
- Cada previsão é gravada antes de o resultado existir, e o modelo só aprende com sinais já resolvidos.
- Todo sinal é comparado com um controle sorteado. Se não ganhar do controle, não vale.
- O backtest é tratado como otimista e nunca libera dinheiro. Só o resultado ao vivo conta.

O projeto cresceu para uma mesa de robôs de day trade que roda na nuvem pelo GitHub Actions, com carteiras de teste e um modelo em LightGBM, sempre seguindo o mesmo princípio: nada entra na mesa sem pré-registro e teste.

## 📜 Certificações

Anthropic (AI Fluency) · Cisco (Networking Basics e Introdução à Cibersegurança) · IBM (AI Fundamentals) · Coursera (Generative AI for Security) · freeCodeCamp (Python) · CS50 de Harvard (Fundação Estudar)

## 🤝 Vamos nos conectar?

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alberto-matheus-168b6a174)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:matteusmadureira010197@gmail.com)
