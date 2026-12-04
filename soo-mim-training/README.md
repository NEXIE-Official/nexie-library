# Soo-mim — Artist Development Portal

Portal estático de treinamento da ZHYT SONG para Soo-mim (A.X.S.).

## Deploy gratuito na Vercel

1. Entre em https://vercel.com/new e conecte a conta GitHub que tem acesso ao repositório `NEXIE-Official/nexie-library`.
2. Importe esse repositório.
3. Em **Root Directory**, escolha `soo-mim-training`.
4. Framework Preset: **Other**. Build Command: deixe em branco. Output Directory: `.`.
5. Clique em **Deploy**. A Vercel publicará a página e fornecerá uma URL `.vercel.app`.

A aplicação é HTML/CSS/JavaScript estático, sem build, banco de dados ou custo de servidor. O progresso é salvo no armazenamento local do navegador/dispositivo em que Soo-mim preencher a atividade.

## Recebimento por e-mail

O botão **Finalizar e enviar** usa o serviço FormSubmit (AJAX) para encaminhar as respostas a `hrzhytsong@gmail.com`.

**Ativação obrigatória:** na primeira submissão real, o FormSubmit envia uma mensagem de confirmação para esse endereço. O responsável pelo RH deve abrir o e-mail e clicar no link de ativação. Até isso ser feito, não considere o fluxo de e-mail validado. Faça uma submissão de teste e confirme que a mensagem chegou antes de entregar o link à artista.

O serviço externo de formulário tem suas próprias políticas e limites. A aplicação não guarda cópia remota das respostas; mantém rascunho no navegador da artista até o envio.

## Conteúdo e privacidade

- O formulário não pede senha ou dados sensíveis.
- As respostas ficam no armazenamento local do navegador até o envio.
- Recomenda-se que Soo-mim use um dispositivo pessoal e não limpe os dados do navegador antes de enviar.
- Para manter uma cópia manual, use a opção Imprimir do navegador e escolha Salvar como PDF.
