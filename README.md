# MiniGPT-BR

Um modelo de linguagem estilo GPT em português, construído do zero, peça por peça, com fins de aprendizado e portfólio.

## Objetivo

Entender e implementar, sem atalhos, todas as etapas de construção de um LLM:
tokenização, arquitetura Transformer, pré-treinamento, ajuste fino, alinhamento e publicação.

## Roteiro

- [x] Semana 1: estrutura do projeto e ambiente
- [ ] Semanas 2 a 6: fundamentos (corpus, NumPy, bigrama, rede neural e backpropagation do zero)
- [ ] Semanas 7 a 10: PyTorch, tokenizador BPE próprio e embeddings
- [ ] Semanas 11 a 14: atenção, bloco Transformer e GPT completo
- [ ] Semanas 15 a 18: pré-treinamento, avaliação, eficiência e pesos do GPT-2
- [ ] Semanas 19 a 22: Hugging Face, ajuste fino (SFT), LoRA e alinhamento (DPO)
- [ ] Semanas 23 e 24: avaliação, segurança, API e demo pública

## Dados

Textos em português em domínio público (por exemplo, obras de Machado de Assis).

## Estrutura

    data/        textos brutos e processados (não versionados)
    src/         código do modelo
    notebooks/   experimentos e explicações
    tests/       testes automáticos
    docs/        diagramas e textos de apoio

## Autor

Cezar de Sousa Tosta. Acompanhe a construção no [LinkedIn](https://www.linkedin.com/in/cezar-tosta/).

## Licença

MIT