# Troca do modelo local da AI

A AIFOS escolhe e distribui um único pacote ativo por instalação. O primeiro modelo é o Qwen 3.5 0.8B. O Aink apresenta apenas a AI, sem seletor, importação de pesos ou ajuste técnico de modelo. Manter créditos e avisos de licença na documentação distribuída.

## Separação de responsabilidades

- O editor envia intenção, seleção, contexto autorizado e limites. Recebe trechos, propostas estruturadas ou erros e pode cancelar. Nunca seleciona o fornecedor nem conhece caminhos de pesos.
- O núcleo Rust mantém regras de autoria, autorização, prévia e reversão fora do modelo. Guarda documentos, conversas e decisões em formatos independentes do fornecedor. Após a troca, refazer apenas caches derivados incompatíveis.
- O adaptador traduz pedidos para o formato de conversa do modelo, aplica o limite de contexto, interpreta a saída e gerencia o processo local. Inicialmente usa llama.cpp. Uma arquitetura incompatível pode exigir atualização desse adaptador e do motor, sem reescrever o editor.
- Cada pacote tem um manifesto versionado com identificação, revisão e origem dos pesos, tamanho e hash de cada arquivo, licença, quantização, perfil de conversa, parâmetros permitidos, versão do contrato, motor compatível, RAM e espaço necessários. Nenhum comando arbitrário no manifesto. Apenas pacotes assinados pela AIFOS. Chaves privadas e pesos ficam fora do Git.

## Procedimento para a AIFOS

1. Validar qualidade em português, regras de autoria, licença de redistribuição, memória e latência com navegador aberto. Recusar regressões que impeçam a escrita. Para computadores incompatíveis, manter a versão funcional.
2. Entregar o pacote separadamente ou dentro de um instalador offline. Verificar assinatura, arquivos, compatibilidade e espaço temporário antes de substituir qualquer componente. Atualizações comuns do editor não exigem baixar o modelo de novo.
3. Preparar o candidato em diretório separado. Aguardar o término da geração e encerrar o processo antigo. Nunca carregar os dois modelos na RAM ao mesmo tempo.
4. Testar o candidato com texto fictício, geração curta, cancelamento e validação de uma proposta. Se passar, registrar a troca de forma atômica com estado de confirmação pendente. Persistir a referência anterior para recuperação.
5. Confirmar após reinício saudável e geração de teste. Só então remover os arquivos exclusivos do pacote anterior. Repetir a limpeza se houver arquivo bloqueado. Preservar documentos e histórico.
6. Em caso de falha ou interrupção antes da confirmação, restaurar o pacote anterior no próximo início. Se nenhum pacote funcionar, manter o editor utilizável e oferecer reparo offline. Após limpeza, uma reversão exige reinstalar um pacote oficial compatível.

## Critérios de aceite antes da distribuição

Simular pacote inválido, falta de espaço, memória insuficiente, falha do motor e desligamento durante cada etapa. Testar atualização offline de A para B, retorno a A e limpeza. Comparar documentos, histórico e decisões antes e depois. Verificar que nenhum seletor aparece e que o pacote novo respeita as mesmas permissões. Executar testes de contrato com dois adaptadores simulados, sem dependências de Qwen no editor.
