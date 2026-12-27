# Arquitetura proposta para implementação

Windows primeiro. Tauri 2 com Rust e interface Svelte 5, TypeScript e CSS. CodeMirror 6 para prosa em Markdown e TXT. Validar transparência, foco e janela auxiliar antes de prometer equivalência em outros sistemas.

| Diretório previsto | Responsabilidade |
|---|---|
| src/Desktop | Interface Svelte, estado visual, editor, navegação e prévias |
| src-tauri | Entrada nativa, janelas, permissões e serviços Rust. Estrutura de módulos a criar na implementação |
| src/Core e src/Application | Reservas conceituais para regras e casos de uso. Implementar como módulos Rust internos, sem duplicar camadas |
| src/Infrastructure e src/AI | Reservas para armazenamento e assistência, também no núcleo Rust |
| tests | Unidade, integração, interface, desempenho e exemplos fictícios |
| packaging | Receitas de distribuição, licenças e versões |
| artifacts e local | Saídas de trabalho, referências, modelos e dados privados fora do Git |

O texto original reside em arquivos comuns UTF-8. SQLite com FTS5 guarda índice reconstruível. Exportar também decisões confirmadas, vínculos e categorias permanentes em metadados portáveis. Detectar mudanças externas, conflitos e diretórios sincronizados. Manter histórico e recuperação separados do índice.

Interface → comandos Rust restritos → serviço de documentos ou gerenciador da AI. Executar llama.cpp em processo local separado, uma geração por vez, apenas texto, sem raciocínio prolongado quando configurável. Restringir a loopback com porta dinâmica, segredo temporário no núcleo e autenticação. Encerrar ao sair, cancelar ou liberar por inatividade. Validar suporte da versão empacotada a cada opção. Nunca carregar modelos de terceiros indicados por documentos.

Instalador offline de Windows com um modelo, runtime compatível, WebView2 offline e avisos. Atualizar aplicativo e pesos separadamente. Rever origem, licenças, hashes, assinaturas e restauração antes da distribuição.

Seguir [o procedimento de troca](MODELOS.md). Versionar somente fontes e documentação do projeto. Excluir dados privados, pesos e builds.
