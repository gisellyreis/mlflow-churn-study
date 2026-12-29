# Model Churn com MLflow

Estudo de MLflow: treino de um modelo de churn (Random Forest), registro dos experimentos e uso do modelo salvo para previsão.

## Arquivos

- `train.py`: treina o modelo e registra parâmetros e métricas no MLflow
- `predict.py`: carrega a última versão do modelo registrado e faz previsões
- `data/abt.csv`: base de dados

## Passo a passo

Requer [uv](https://docs.astral.sh/uv/). Os comandos são para macOS/Linux, na raiz do projeto.

**1. Criar e ativar o ambiente**

```bash
uv venv --python 3.10 --seed
source .venv/bin/activate
```

**2. Instalar as dependências**

```bash
uv pip install -r requirements.txt
```

**3. Criar o kernel**

```bash
python -m ipykernel install --user --name model_churn --display-name "model_churn"
```

No VS Code, selecione o kernel `model_churn` para executar as células `# %%`.

**4. Subir o servidor do MLflow**

```bash
uvx mlflow server
```

Deixe esse terminal aberto e acesse http://localhost:5000.

**5. Treinar e prever**

1. Execute `train.py`.
2. Na interface do MLflow, abra o run e registre o modelo com o nome `churn`.
3. Execute `predict.py`.

## Referência

Curso de MLflow do canal Téo Me Why: [playlist no YouTube](https://www.youtube.com/watch?v=W8bxk42C9UE&list=PLvlkVRRKOYFQeQEA5Lc0US9i-EK8eGgrs)
