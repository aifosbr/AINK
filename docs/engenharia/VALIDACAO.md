# V0 • Avaliação da AI em português brasileiro

Hipóteses sem medição local. Tamanhos dos pesos GGUF Q4_K_M, em unidades decimais. A memória inclui também contexto, buffers, runtime e editor.

| Modelo | Arquivo | Decisão |
|---|---|---|
| [Qwen 3.5 0.8B](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/tree/main) | 533 MB | Modelo escolhido, quantização proposta |

## Protocolo

- Verificar licença, revisão, hash, template de conversa e compatibilidade do GGUF com o llama.cpp escolhido. Sem treino inicial.
- Testar CPU no Ryzen 7 5700U com 5,86 GiB utilizáveis e separadamente em equipamento de 4 GB. Repetir com navegador e outros programas abertos, registrando abas, memória disponível antes, pico total, paginação, tempo até primeira palavra e digitação durante geração. Três repetições por cenário, a frio e aquecido.
- Uma sessão, contexto de 2.048 tokens, ensaio de 1.024 sob pressão. Reservar espaço para resposta. Descarregar após inatividade. Se faltar memória, manter edição e recuperação, explicar a pausa e oferecer nova tentativa. Evitar troca silenciosa de modelos.
- Usar 30 pedidos fictícios, cinco em cada grupo — revisão de voz, explicações, capítulos, construção de mundo, matéria factual, organização. Repetir após rejeição de sugestão e com dados contraditórios. Avaliação cega de 0 a 2 para clareza, português, preservação de voz e respeito às decisões. Registrar falhas separadas de fatos inventados e invasão da autoria.
- Medir se o Qwen 3.5 0.8B atende ao contrato da AI sem interromper a escrita. Se falhar em 4 GB, registrar a limitação e rever os requisitos.

## Interface e dados

Testar CodeMirror 6 com prosa, acentos, emojis, parágrafos extensos, busca, colagem, IME, leitor de tela, atalhos e documentos de 1 mil, 100 mil e 1 milhão de palavras. Verificar foco do menu em escalas diferentes. Simular queda, disco cheio, seleção desatualizada e edição externa. Validar restauração, prévia e reversão. Testar sem rede e inspecionar logs para garantir ausência de conteúdo pessoal.