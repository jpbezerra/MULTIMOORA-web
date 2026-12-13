# MULTIMOORA-web

Aplicação web que resolve problemas de decisão multicritério com o método **MULTIMOORA** (Sistema de Razões + Ponto de Referência + Forma Multiplicativa Completa, agregados pela teoria da dominância).

- **Aplicação em produção:** https://multimoora-web.vercel.app
- **Artigo base:** Brauers, W. K. M.; Zavadskas, E. K. (2010). [Project management by MULTIMOORA as an instrument for transition economies](https://journals.vilniustech.lt/index.php/TEDE/article/view/5832). *Technological and Economic Development of Economy*, 16(1), 5–24. doi:[10.3846/tede.2010.01](https://doi.org/10.3846/tede.2010.01)
- **Slides do seminário:** [docs/slides-seminario.pdf](docs/slides-seminario.pdf) ([Google Slides](https://docs.google.com/presentation/d/1-i53nj2nmSsPQL0wVQx4wJhtBaI591flf8xyqsBQOR8/edit?usp=sharing))
- **Slides da apresentação final:** [docs/apresentacao-final.pdf](docs/apresentacao-final.pdf) ([PPTX](docs/apresentacao-final.pptx))

## Autores

Diego Lyra, Hugo Nicéas e João Pedro Bezerra — disciplina **Sistemas de Apoio à Decisão**, Centro de Informática (CIn), UFPE, 2026.2.

![Tela da aplicação com o exemplo dos notebooks: entrada, ranking final, as três partes e a matriz ponderada](docs/images/app.png)

## O método em resumo

1. **Normalização vetorial:** x\*ᵢⱼ = xᵢⱼ / √(Σᵢ xᵢⱼ²); os pesos wⱼ são normalizados para somar 1.
2. **Sistema de Razões:** yᵢ = Σ benefícios wⱼx\*ᵢⱼ − Σ custos wⱼx\*ᵢⱼ (maior é melhor).
3. **Ponto de Referência:** rⱼ = melhor valor ponderado de cada critério; zᵢ = maxⱼ |rⱼ − wⱼx\*ᵢⱼ| (menor é melhor).
4. **Forma Multiplicativa Completa:** Uᵢ = Π benefícios xᵢⱼ^wⱼ / Π custos xᵢⱼ^wⱼ (maior é melhor).
5. **Teoria da dominância:** junta os três rankings no ranking final.

## Stack

Frontend React + TypeScript (Vite) · Backend FastAPI (Python, NumPy).

## Como usar

1. Informe alternativas, critérios, tipo (benefício/custo) e pesos na tabela — ou clique em **Importar CSV** / **Exemplo (notebooks)**.
2. Clique em **Calcular**: aparecem o ranking final, os três rankings parciais e a matriz ponderada.
3. **Exportar CSV** ou **Exportar PDF** (diálogo de impressão do navegador → Salvar como PDF).

Formato do CSV (separador `,` ou `;`):

```
Alternativa,Preço,Desempenho,Bateria,Peso
Tipo,custo,benefício,benefício,custo
Peso,0.35,0.30,0.20,0.15
A1,4500,7800,8,1.8
A2,5200,9200,6,2.1
```

Notas: pesos são normalizados para somar 1; valores devem ser ≥ 0 (zero na forma multiplicativa vira 0,01); a dominância é calculada contando quantas alternativas cada uma domina (melhor em mais partes que a outra), e ciclos viram empate.

## Instalação (desenvolvimento)

```bash
# backend
cd backend
pip install -r requirements-dev.txt
uvicorn main:app --reload          # http://localhost:8000

# frontend (outro terminal)
cd frontend
npm install
npm run dev                        # http://localhost:5173 (proxy /api -> :8000)
```

## Testes

```bash
cd backend && python -m pytest     # reproduz o exemplo do seminário (A3 ≻ A4 ≻ A1 ≻ A2)
cd frontend && npm test            # parsing de CSV
```

## Deploy

Na Vercel: `vercel.json` define dois serviços (backend FastAPI em `/api`, frontend Vite em `/`). Alternativa com Docker: o `Dockerfile` gera o frontend e o serve pelo próprio FastAPI (uma única porta, usa `$PORT`). Em Render/Railway/Fly.io: novo serviço web a partir deste repositório, runtime Docker.
