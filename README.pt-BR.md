# Suporte do MCP4Unreal

Este é o repositório público oficial de suporte do MCP4Unreal.

**Idiomas:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Suporte oferecido: MCP4Unreal 1.0.1 para Unreal Engine 5.8 em Windows x64, somente editor. Outras versões do motor, outras plataformas e jogos empacotados não são suportados.

## Documentação

Este repositório não hospeda os guias. A documentação vem dentro do plugin, na pasta `Docs`: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: requisitos, instalação e ativação do plugin, o endpoint do editor, a ponte STDIO, verificação da configuração, atualização e desinstalação.
- `QUICK_START.md`: suas primeiras chamadas: uma verificação de integridade, listar ferramentas e atores, visualizar uma alteração e executar um fluxo de demonstração.
- `CLIENT_SETUP.md`: como conectar um cliente MCP por Streamable HTTP ou STDIO, o token de autenticação, modelos de clientes, verificação e falhas de conexão comuns.
- `COMPATIBILITY.md`: o motor e a plataforma suportados, os transportes e clientes cobertos e observações sobre módulos opcionais.
- `LIMITATIONS.md`: o que a versão 1.0.1 não cobre e o escopo de cada área de ferramentas.
- `SECURITY.md`: o guia de segurança do plugin: o token de autenticação, o padrão somente loopback, limites de taxa, execução de Python, etapas de confirmação e privacidade dos relatórios de suporte.
- `TROUBLESHOOTING.md`: sintomas comuns com causas e soluções, e como exportar um pacote de suporte.
- `EXAMPLES.md`: exemplos completos que usam as ferramentas incluídas no plugin.

## Antes de abrir uma issue

1. Confirme as versões do MCP4Unreal e do Unreal Engine.
2. Pesquise as issues existentes e reduza a reprodução ao menor número de passos possível.
3. Use o formulário de [relato de bug](../../issues/new?template=bug_report.yml&language=Portugu%C3%AAs%20%28Brasil%29) ou [solicitação de recurso](../../issues/new?template=feature_request.yml&language=Portugu%C3%AAs%20%28Brasil%29).
4. Você pode escrever em português; não precisa traduzir o relato para inglês.

No Unreal Editor, a ação **Abrir chamado no GitHub** (nas Preferências do editor, em MCP4Unreal, nas ações rápidas de Integridade do MCP e na caixa de diálogo exibida após uma falha) abre o formulário de relato de bug no navegador depois que você confirma. Ela preenche antecipadamente o idioma, a versão do MCP4Unreal, a versão do Unreal Engine, a versão do Windows e um resumo. Confira esses campos e adicione o restante. Nada é enviado automaticamente.

## Informações necessárias

- A versão do MCP4Unreal e a versão ou build do Unreal Engine.
- A versão do Windows, o cliente MCP que você usa e o modo de conexão (Streamable HTTP ou STDIO).
- O nome exato da ferramenta, se você souber.
- Passos de reprodução claros, o resultado esperado e o resultado real.
- Se uma chamada com falha informou `possibly_applied`.
- O código e a mensagem de erro da resposta da ferramenta, e os parâmetros da solicitação enviada (remova antes tokens, caminhos privados e nomes privados).
- Se a resposta trouxe `truncated` ou uma recusa.
- Somente quando for relevante, um trecho curto do log, com dados sensíveis removidos.
- Opcional: um pacote de suporte local sanitizado. No seu cliente MCP, execute `diagnostics.preview_support_bundle` e revise o resultado; depois execute `diagnostics.export_support_bundle {"confirm_mutation": true}`. O zip é gravado em `Saved/MCP4Unreal/SupportBundles`, dentro do seu projeto. Se você anexar um pacote revisado, informe o `bundle_id` dele.

## Proteja seus dados

Nunca publique tokens de autenticação, prompts privados, detalhes de projetos não lançados, credenciais, endpoints privados, caminhos absolutos do projeto, minidumps ou pacotes de suporte não revisados. O MCP4Unreal não deve criar issues nem enviar pacotes automaticamente. Revise todo texto pré-preenchido e anexo antes do envio.

Para vulnerabilidades de segurança, siga [SECURITY.md](SECURITY.md) em vez de abrir uma issue pública.
