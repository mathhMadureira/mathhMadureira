![Alberto Matheus Madureira](assets/banner.png)

## Sobre mim

Sou o Alberto, tenho 29 anos e moro em Belém, no Pará.

Comecei trabalhando com atendimento ao público, como atendente e operador de caixa. Depois entrei na Organização Social Pará2000, onde passei quase seis anos como técnico de TI. Lá eu era a pessoa que resolvia o que envolvia tecnologia: atendimento aos usuários, presencial e remoto, manutenção dos computadores, rede, firewall com pfSense, monitoramento com Zabbix, os sites da instituição em WordPress e também análise de dados e auditoria dos equipamentos.

Foi resolvendo chamado que eu aprendi a gostar de entender por que as coisas quebram. Hoje curso Ciência da Computação na Estácio e, em janeiro de 2027, começo o Técnico em Administração pelo IFPA. Nos projetos, uso Python para construir ferramentas com agentes de IA, sempre com a mesma preocupação de quem trabalhou com suporte: antes de deixar um sistema agir sozinho, quero saber como ele falha e como pará-lo.

Meu objetivo é trabalhar com engenharia de IA e segurança. Estou aberto a vagas de suporte, infraestrutura, NOC e SOC, presenciais em Belém ou remotas.

## Projetos

### [orka](https://github.com/mathhMadureira/orka)

Agentes de IA às vezes entram em loop repetindo uma chamada que falhou, gastam dinheiro sem pedir ou executam ações que não têm volta, como apagar dados. O Orka fica entre o agente e essas ações.

Com um decorator (`@orka.guard`), cada chamada do agente passa por uma sequência de checagens antes de ser executada:

- **Loop:** se o agente repete a mesma ação que falhou, a execução é cortada.
- **Gasto:** cada execução tem um limite de custo. Passou do limite, para.
- **Regras:** ações podem ser bloqueadas por tipo de tarefa, domínio ou nível de risco.
- **Aprovação humana:** ações de alto risco ficam esperando alguém aprovar.
- **Registro:** tudo vai para um log encadeado com SHA-256, então dá para provar que nada foi alterado depois.

Um painel mostra em tempo real cada execução e quanto dinheiro foi economizado com os loops e gastos que o Orka barrou.

Os SDKs em Python e TypeScript são abertos (licença MIT) e funcionam com LangChain, CrewAI, AutoGen, OpenAI e MCP. O pacote Python está no PyPI:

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

O sistema é só de leitura, sem chave de corretora. Tem um robô para a Binance que roda simulado, com stop diário e um arquivo que para tudo na hora. Também testo compras de diretores registradas na SEC e a previsão da direção do BTC em 1, 5 e 15 minutos, cada teste com suas próprias regras.

Python, SQLite, systemd e um painel web próprio.

## Ferramentas

Python · TypeScript · Linux · Git · Redes (TCP/IP, DNS, DHCP) · pfSense · Zabbix · WordPress · Windows

## Estudando agora

Linux e redes pela Cisco Networking Academy e a trilha de IA da Oracle (OCI AI Foundations).

Certificações: Anthropic (AI Fluency), Cisco (Networking Basics e Introdução à Cibersegurança), IBM (AI Fundamentals), Coursera (Generative AI for Security), freeCodeCamp (Python) e CS50 de Harvard pela Fundação Estudar.

## Contato

matteusmadureira010197@gmail.com · [LinkedIn](https://www.linkedin.com/in/alberto-matheus-168b6a174)
