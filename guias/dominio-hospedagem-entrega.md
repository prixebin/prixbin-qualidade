# Padrão de domínio, hospedagem e entrega de sites

Use este guia ao montar a proposta e antes de publicar um site de cliente. O objetivo é separar três coisas: o domínio do cliente, o ambiente onde o site roda e o repositório usado para desenvolver e publicar.

## 1. Domínio fica com o cliente

- O cliente registra e renova o domínio diretamente no registrador, no próprio CPF ou CNPJ. Para domínios .br, orientamos o registro pelo Registro.br. O registro e a renovação não fazem parte da hospedagem.
- Se o cliente já tem domínio, apontamos o endereço para o novo site sem mudar a titularidade. Com autorização, a Prix&Bin pode atuar como contato técnico para cuidar do DNS. Não precisa receber a senha da conta do titular.
- Antes de alterar DNS, confira os registros em uso, inclusive os do e-mail. Preserve os registros que não fazem parte da mudança e teste site, HTTPS e, quando afetado, o fluxo de e-mail após a publicação.

## 2. Hospedagem e suporte na proposta

A proposta separa **implantação**, **hospedagem**, **manutenção** e **domínio**. Identifique quem contrata a hospedagem e quem administra a publicação. Na hospedagem gerenciada pela Prix&Bin, informe se ela é anual ou se já está incluída na mensalidade, sem cobrar as duas modalidades pelo mesmo período.

| Modalidade | O que explicar ao cliente |
| --- | --- |
| Hospedagem anual sem plano mensal | Atendimento para falhas técnicas cobertas pela proposta, sem alterações de conteúdo e sem chamados pela Área do Cliente. |
| Plano mensal de manutenção | Acesso à Área do Cliente para chamados. Pequenas alterações, como atualizar contato, endereço, logotipo ou imagem fornecida no formato correto, dentro da franquia descrita na proposta. O que sair do escopo precisa de orçamento e aprovação antes da execução. |

Revisões para aprovar a entrega fazem parte da implantação. Mudanças de conteúdo **depois** da aprovação seguem as condições de manutenção. Informe na proposta a franquia de alterações, os canais, os prazos e as condições de encerramento. Não prometa manutenção ilimitada.

## 3. O que publicar e o que entregar

| Tipo de projeto | O que vai para a hospedagem |
| --- | --- |
| Astro em modo estático | A saída do build, normalmente `dist/`. Não é preciso enviar o projeto Astro ou clonar o repositório na conta do cliente. |
| HTML, CSS e JavaScript sem build | Os arquivos necessários para servir o site e suas mídias. O que o navegador recebe, inclusive o JavaScript, pode ser inspecionado. |
| Site dinâmico em PHP | Os arquivos PHP necessários ficam no servidor que os executa. Um administrador da hospedagem pode ler ou copiar os arquivos instalados ali, mesmo que o repositório GitHub seja privado. Se a lógica não pode ser entregue, hospede-a sob controle da Prix&Bin e exponha somente a API necessária. |

O repositório de desenvolvimento e seu histórico ficam privados. Em hospedagem do cliente, publique apenas o pacote necessário para rodar o projeto, sem clonar o repositório completo. Não inclua configuração privada, segredos, backups, logs nem credenciais na pasta servida ao público. Se houver credenciais para uma API, configure-as no servidor que faz a chamada, nunca no JavaScript público.

A entrega pode incluir acesso ao painel **quando contratado**, instruções de uso e exportação do conteúdo, das mídias e dos dados do próprio cliente, conforme a proposta e as permissões aplicáveis. Documente como pedir exportação e o que acontece com o serviço no encerramento. A entrega do site em funcionamento não significa transferência do repositório nem do código proprietário.

## 4. Checklist antes de publicar

- [ ] Titularidade e renovação do domínio claras na proposta e no FAQ.
- [ ] Hospedagem, suporte e franquias descritos separadamente, sem promessa genérica de domínio incluso.
- [ ] Conferidos Home, páginas comerciais e regionais, FAQ, Termos, traduções e descrições de compartilhamento.
- [ ] Decidido o que roda na infraestrutura do cliente e o que fica na Prix&Bin.
- [ ] Pacote publicado sem repositório, segredos ou backups expostos.
- [ ] Conferidos HTTPS, DNS e fluxo principal do site publicado. Se houve mudança em registros do e-mail, conferido também o envio e o recebimento.
- [ ] Registrados os acessos de entrega, as opções de exportação e o canal de suporte.

**Referências:** [Contatos de domínio no Registro.br](https://registro.br/ajuda/gerenciamento-de-conta/), [publicação com Astro](https://docs.astro.build/en/guides/deploy/) e [publicação com Git no cPanel](https://docs.cpanel.net/knowledge-base/web-services/guide-to-git-deployment/).
