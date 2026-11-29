# WeCharge

Plataforma web para gestão de eletropostos. O **motorista** encontra um carregador, inicia a recarga por QR Code ou token e paga pelo próprio site. O **operador** (dono do ponto) cadastra carregadores no mapa, define a tarifa e acompanha energia vendida e receita.

Projeto desenvolvido em equipe na FIAP para o **GoodWe EV Challenge 2026**.

![Tela de login](docs/login.png)

## O que o sistema faz

**Motorista**
- Adiciona um carregador por **QR Code** ou por um token de 5 caracteres
- Acompanha a recarga em tempo real: porcentagem da bateria, kWh consumidos, tempo e custo
- Paga por Pix, cartão de crédito ou débito e consulta o histórico
- Encontra carregadores próximos em um mapa e pergunta em linguagem natural ao assistente **WeChat** (IA)

**Operador**
- Cadastra pontos de recarga no mapa e define o preço do kWh
- Gera o QR Code de cada carregador
- Vê sessões em andamento, energia vendida e receita

![Painel do operador](docs/operador.png)

![Recarga em andamento](docs/carregando.png)

> **Sobre o escopo:** o WeCharge é uma solução de software que **simula** o comportamento de um carregador AC (potência, bateria e tarifa configuráveis). Não há hardware físico conectado. Os valores ficam centralizados no topo de `painel/models.py`, prontos para receber dados reais de um equipamento.

## Decisões técnicas

- **IA que não inventa dados.** O assistente WeChat só interpreta a pergunta e formata a resposta. A busca do local e o cálculo de distância são feitos em Python, de forma determinística, então ele não cria carregadores, endereços ou distâncias. Primeiro procura nos pontos cadastrados e só depois consulta o OpenStreetMap (Nominatim).
- **Máquina de estados da sessão:** `adicionado → liberado → carregando → aguardando_pagamento → concluído`. Uma constraint no banco (`uma_sessao_ativa_por_ponto`) garante que um ponto nunca atende duas sessões abertas ao mesmo tempo.
- **Preço congelado por sessão.** A tarifa vigente é copiada para a sessão ao iniciá-la, então mudar o preço no painel do operador não altera cobranças em andamento.
- **Cobrança de tempo excedente.** Depois que a bateria enche, o tempo extra no ponto passa a ser cobrado, o que incentiva liberar a vaga.
- **Isolamento de dados.** Todas as consultas filtram pelo usuário logado, e as chamadas que alteram dados exigem token CSRF.
- **Suporte híbrido.** O chat usa IA para perguntas frequentes, mas o pedido de falar com uma pessoa é detectado por regra (regex) e encaminha para o e-mail da equipe.

## Arquitetura

```mermaid
flowchart TD
    subgraph Contas["App contas — autenticação"]
        B1[Cadastro / Login]
        B2["is_staff define o perfil"]
    end

    subgraph Operador["App operador — dono do ponto"]
        A1["Cadastra PontoCarregamento\nnome, endereço, mapa Leaflet, tarifa"]
        A2["Token de 5 caracteres + QR Code"]
        A3["Dashboard: sessões, kWh vendidos,\nreceita e lucro estimado"]
    end

    subgraph Painel["App painel — motorista"]
        C1[Adicionar carregador\nvia QR Code ou token]
        C2[Liberar / Iniciar sessão]
        C3["Tempo real: kWh, % bateria, custo"]
        C4[Finalizar + cobrança\nde tempo excedente]
        C5[Pagamento Pix / crédito / débito]
        C6["WeChat — assistente de IA\n(carregador mais próximo)"]
    end

    subgraph Paginas["App paginas — área pública"]
        P1[Site institucional]
        P2["Suporte com chat\n(FAQ + encaminha para humano)"]
    end

    DB[("SQLite\nPontoCarregamento · Carregador · Perfil")]
    EXT1["OpenStreetMap / Nominatim\n(geocodificação gratuita)"]
    EXT2["API OpenAI\n(interpreta a pergunta)"]

    B1 --> B2
    B2 -->|is_staff = True| Operador
    B2 -->|is_staff = False| Painel
    A1 --> A2 --> DB
    C1 -->|valida token/QR| DB
    C2 --> C3 --> C4 --> C5 --> DB
    DB --> A3
    C6 --> EXT2
    C6 -->|distância calculada em Python| EXT1
    C6 --> DB
    P2 --> EXT2
```

| App Django | Responsabilidade |
|---|---|
| `contas` | Cadastro, login e perfil. O campo `is_staff` separa motorista (`/painel/`) de operador (`/operador/`) |
| `operador` | Pontos de carregamento, mapa, QR Code e dashboard de energia e receita |
| `painel` | Sessão de recarga, cálculo de energia e custo, pagamento, histórico e assistente WeChat |
| `paginas` | Site público e chat de suporte |
| `core` | Configurações e rotas |

## Tecnologias

Python · Django 5 · SQLite · JavaScript · Leaflet e OpenStreetMap · API da OpenAI · qrcode (Pillow)

## Como rodar

```bash
python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # no Windows: copy .env.example .env
python manage.py migrate
python manage.py runserver
```

Abra http://127.0.0.1:8000. O arquivo `.env` guarda a `OPENAI_API_KEY`, usada pelo assistente WeChat e pelo chat de suporte. Sem a chave, o resto do sistema funciona normalmente e o chat mostra um aviso.

### Dados de demonstração

1. Rode `python manage.py popular_demo`. Na primeira vez ele cria as contas de teste e avisa que ainda não há pontos de carregamento.
2. Entre em http://127.0.0.1:8000/conta/login/ como `adm1` e cadastre alguns pontos no painel do operador (com endereço e preço do kWh).
3. Rode `python manage.py popular_demo` de novo. Agora ele cria as recargas em andamento e o histórico.

As contas de teste são `adm1`, `adm2`, `adm3` (operadores) e `motorista1` a `motorista4`, todas com a senha `Wecharge2026`, que serve **apenas para demonstração local**. Para apagar tudo, use `python manage.py limpar_dados`.

### Testes

```bash
python manage.py test
```

São 30 testes automatizados cobrindo contas, permissões, sessões de recarga, pagamento e painel do operador.

## Equipe

Victor Vieira Galvão, Miguel, Isabela, Gustavo e Artur (FIAP).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
