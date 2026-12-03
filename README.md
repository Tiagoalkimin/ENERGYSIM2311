# EnergySim

Simulador educativo de consumo de energia em computadores. O roteiro abre em **Qual é o problema?** e segue pela introdução, demonstração rápida, comparativo, teste de estresse e conclusão.

## Executar

Use Python 3.12, a versão validada para o projeto. Abra o terminal na pasta que contém `app.py`.

```bash
python -m venv .venv
```

No Windows:

```powershell
.venv\Scripts\activate
```

No macOS ou Linux:

```bash
source .venv/bin/activate
```

Instale e execute:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Abra http://localhost:8501. O tema é carregado da pasta .streamlit, por isso execute na pasta do projeto. A interface não requer serviços externos, sensores ou conta. Faça a instalação das dependências antes do evento.

## Publicar no Streamlit Community Cloud

Se você recebeu o projeto em ZIP, extraia a pasta `EnergySim` e rode `git init -b main` nela para criar o repositório local.

1. No GitHub Desktop, adicione a pasta que contém `app.py` em **File → Add local repository**. Faça o primeiro commit se a pasta veio do ZIP. Com a branch `main` selecionada, use **Publish repository**.
2. Em [Streamlit Community Cloud](https://share.streamlit.io/), conecte sua conta do GitHub e selecione **Create app**. Escolha seu repositório e preencha **Branch** com `main` e **Main file path** com `app.py`.
3. Em **Advanced settings**, escolha **Python 3.12**. O Community Cloud instala as dependências de `requirements.txt` e carrega o tema de `.streamlit/config.toml`. O app usa dados simulados e dispensa configuração de segredos.
4. Clique em **Deploy** e abra o endereço `streamlit.app` gerado.

## Roteiro interativo

1. Na tela **Por que o formato dos componentes importa?**, clique em **Abrir demonstração rápida**. Observe os indicadores de um PC intermediário executando navegador e documentos.
2. Clique em **1. Mostrar consumo extra** para simular processos em segundo plano e ver exemplos de possíveis causas. Os gráficos acompanham potência, temperatura e uso de CPU e GPU. Use **Avançar 30 s** ou **Avançar 2 min** para observar a evolução da etapa atual.
3. Clique em **2. Simular otimização** para ver o que mudou. Em **Ver comparativo**, confira o antes e depois, com a redução de potência e a economia projetada.
4. Avance para o **teste de estresse**, que apresenta as configurações de um PC de entrada e um topo de linha antes de executar a mesma tarefa pesada nos dois.
5. Explore o resultado e a explicação térmica, depois clique em **Ir para a conclusão**. Na etapa 16 de 16, **Recomeçar roteiro** retorna à primeira tela.

Os dois cliques não impõem duração mínima. O roteiro em docs/ROTEIRO_HACKATHON.md distribui a explicação em 120 segundos, dentro da faixa solicitada de 90 a 150 segundos. A duração ao vivo depende do apresentador.

## Valores e limites

Todos os indicadores são simulados. A carga do navegador e dos documentos permanece fixa. Os processos extras aumentam o uso total da CPU e da GPU, acrescentando 90 W no computador de referência. A otimização remove essa carga extra e devolve os indicadores aos níveis iniciais.

A faixa esperada usa as faixas originais da tarefa e a margem de detecção de 15%. O cálculo de potência e a resposta térmica de primeira ordem reutilizam o motor original. Cada cenário avança 180 segundos simulados sem espera real. A temperatura exibida após a intervenção representa o final desse intervalo, não resfriamento instantâneo. O cenário escolhido permanece abaixo dos limiares de instabilidade e não apresenta falhas físicas.

O custo mensal considera potência constante por 8 horas diárias, durante 30 dias, com tarifa ilustrativa padrão de R$ 0,90/kWh. Altere a tarifa em **Premissas da simulação e tarifa**.

Fórmulas:

```text
energia mensal = potência em W / 1000 × 8 × 30
custo mensal = energia mensal × tarifa
redução percentual = (potência antes - potência depois) / potência antes × 100
economia mensal = custo antes - custo depois
```

No cenário padrão: 162,4 W antes, 72,4 W depois, redução de 55,4%, economia de 21,60 kWh e R$ 19,44 por mês. Esses números são calculados pelo modelo. A economia usa cenários com a mesma duração mensal, não o histórico acumulado durante os cliques.

## Estrutura do projeto

* app.py: roteiro, introdução, teste de estresse e conclusão.
* ui/demo.py: painel, gráficos e comparativo de antes e depois.
* core/demo.py: fluxo controlado que reutiliza Simulator, inject_waste e apply_decision.
* .streamlit/config.toml: tema claro do app.
* tests/: testes de fluxo, cálculos, persistência, tarifa e compatibilidade.
* docs/: análise inicial, roteiro de apresentação e documentação original.

## Verificação

```bash
python -m unittest discover -s tests -v
```

Os testes cobrem a detecção de consumo extra, a otimização, a tarifa, o reinício, a navegação e o funcionamento básico do simulador, do relatório e do teste de estresse.

## Interface para apresentação em hackathon

A demonstração inicial apresenta indicadores resumidos e uma comparação visual de antes e depois. O código dos cálculos fica em `core/demo.py`.

O roteiro sugerido para apresentar o projeto à banca está em `docs/ROTEIRO_HACKATHON.md`.
