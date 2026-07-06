# Estagiário SIAGE (Versão Flutter)

Assistente de automação escolar nativo do Windows para auxiliar professores no preenchimento de Notas, Frequência e Registros de Aula no portal SIAGE (SEE-PB). 

Esta versão é uma migração completa e otimizada da V1 original em Python para **Flutter Desktop**, garantindo inicialização mais rápida, interface Material 3 responsiva, menor consumo de memória e empacotamento simplificado no padrão `.msix`.

---

## 🚀 Funcionalidades Principais

* **Onboarding Guiado**: Fluxo simplificado de ativação de licença offline e verificação de credenciais antes de liberar o acesso às abas.
* **Validação de Licença e Matrícula**: Verificação de integridade e assinatura criptográfica Ed25519 de forma offline (`license.siage`), com validação cruzada do CPF e contexto de matrícula ativo no SIAGE (lido via DOM/Storage).
* **Lançamento de Frequência via Excel**: Leitura de planilhas de frequência do professor e seleção dinâmica das abas diretamente do arquivo escolhido via dropdown.
* **Lançamento de Notas**: Preenchimento ágil por colagem de texto estruturado.
* **Lançamento de Registros de Aula**: Envio automático e verificação de duplicidade diretamente pela API (Fetch) ou DOM de forma robusta e otimizada.
* **Monitor de Sessão Ativo**: Detector automático de quedas de sessão e logout no SIAGE para revalidação rápida sem perda de dados.
* **Branding e Integração Visual**: Adaptação dinâmica às cores de destaque (Accent Color) do sistema operacional Windows e suporte nativo a temas Claro e Escuro.
* **Logs de Diagnóstico**: Persistência de registros em arquivos JSON Lines (`.jsonl`) no diretório `%LOCALAPPDATA%/Estagiario SIAGE/logs/` com capturas do estado da página (snapshots).


## 🔑 Ativação e Licenciamento

O aplicativo funciona de forma **100% offline**.
1. No primeiro acesso, o assistente solicitará o arquivo de licença `license.siage`.
2. Após carregar o arquivo, insira suas credenciais do SIAGE (CPF e senha).
3. O aplicativo abrirá o Chrome integrado de forma automática para conectar ao SIAGE e validar a matrícula. Uma vez confirmada a validade, a interface do painel do professor é totalmente desbloqueada.
4. Para conveniência, marque a opção **"Salvar login neste computador"** se desejar persistir suas credenciais no cofre seguro do sistema operacional (Windows Credential Manager).

[Estagiário SIAGE - site](https://estagiariosiage.vercel.app/)