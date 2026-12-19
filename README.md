# Engenharia de IA na prática #01 — Quantização de LLMs

Experimento local com Qwen3.5 9B e Ollama. Compara memória teórica e mede inferência real quando executado. Não contém resultados de benchmark inventados.

## Como executar (Windows PowerShell)

1. Instale Python 3.10+ e Ollama: https://ollama.com/download
2. Abra o terminal na pasta do projeto.

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jupyter lab
```

3. Abra `quantizacao_llm.ipynb`, confira a tag do modelo e execute as células em ordem. Ative `BAIXAR` para baixar o modelo. Mantenha Ollama em execução.
4. Revise os resultados e as respostas. A exportação CSV fica local e é ignorada pelo Git.

## Limitações

16 GB de RAM demonstram a restrição de FP16; para comparar ambas as versões use hardware suficiente (32 GB ou mais, conforme configuração). O notebook não mede pico de RAM nem VRAM. A tag FP16 é opcional e deve ser verificada. O notebook foi preparado sem execução de inferência. Não envie documentos privados ao repositório.

## Estrutura

- `quantizacao_llm.ipynb`: experimento reproduzível de inferência local.
- `requirements.txt`: dependências Python do projeto.
- `.gitignore`: evita incluir ambiente virtual e resultados locais.

## Referências
- https://ollama.com/library/qwen3.5/tags
- https://github.com/ollama/ollama-python
- https://docs.ollama.com/
