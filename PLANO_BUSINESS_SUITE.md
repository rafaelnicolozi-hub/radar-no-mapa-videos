# Radar no Mapa — o que você agenda no Meta Business Suite

Você cuida de uma parte só da publicação do perfil Radar no Mapa: agendar os reels no **Instagram @radarnomapa** e na **Página do Facebook "Radar no Mapa"**, pelo Meta Business Suite. Outra IA (o Claude) faz o vídeo, confere os dados e agenda TikTok e YouTube pelo Buffer. Você não cria conteúdo; só agenda o que já estiver pronto.

## 1. Onde ficam os posts

Repositório: https://github.com/rafaelnicolozi-hub/radar-no-mapa-videos (branch `videos`)

Cada post fica numa pasta `AAAA-MM-DD/HHhMM_nome/`, com estes arquivos:

| Arquivo | Para que serve |
|---|---|
| `video.mp4` | Vídeo original. É este arquivo que sobe no Business Suite. |
| `capa.jpg` | Capa do reel. |
| `legenda.txt` | Legenda. Copiar inteira, sem editar. |
| `post.json` | Horário (`horario`, fuso America/Sao_Paulo), aviso do INMET conferido, título. |
| `PRONTO` | Mostra que o post foi conferido e aprovado. |

Link direto de um arquivo:
`https://raw.githubusercontent.com/rafaelnicolozi-hub/radar-no-mapa-videos/videos/AAAA-MM-DD/HHhMM_nome/video.mp4`

**Só agende uma pasta que tenha o arquivo `PRONTO`.** Se a pasta não tiver `PRONTO`, ou se o `post.json` disser `"cancelado": true`, não agende nada. Se o post já estiver agendado e for cancelado, apague o agendamento.

## 2. Quando olhar o repositório

- **Segunda, quarta e sexta:** o reel das 7h fica pronto por volta das 6h. Olhe entre 6h e 6h50.
- **Terça e quinta:** os posts só ficam prontos depois que o Rafael aprova. Olhe quando ele avisar.
- **Noite:** quando houver post à noite (normalmente às 19h45), ele fica pronto até umas 19h.
- **Sábado e domingo:** só agende se aparecer `PRONTO`.

## 3. Como agendar (cada post)

1. Abra o Business Suite no portfólio **"Radar no Mapa"**.
2. Crie um **Reel**.
3. Marque como destino **as duas contas juntas**: Instagram @radarnomapa e Página "Radar no Mapa".
4. Suba o `video.mp4` da pasta. Use sempre esse arquivo, nunca um vídeo baixado do TikTok ou do YouTube, que vem com marca d'água.
5. Cole o texto de `legenda.txt`.
6. Use `capa.jpg` como capa.
7. Ligue o **rótulo de IA** ("Conteúdo de IA" ou "AI info"). Se essa opção não existir, pare e avise o Rafael antes de agendar.
8. Não coloque localização nem marque pessoas.
9. Agende para o `horario` do `post.json`, no horário de Brasília.

## 4. Nunca faça

- Nunca escolha a Página **"Reveravit"** nem o perfil pessoal **Rafael Nicolozi** como destino.
- Não ative o compartilhamento automático de posts e reels do Instagram para o Facebook. Hoje ele está assim e deve continuar: story ativado, posts e reels desativados. Ativar duplicaria o vídeo na Página.
- Não publique no TikTok nem no YouTube. Esses saem pelo Buffer.
- Não mude a legenda, o vídeo nem o horário, e não crie post por conta própria.
- Não use notícia nem imagem de terceiros.
- Não mexa em configurações da conta, da Página ou do portfólio.
- Não salve senha em lugar nenhum.

## 5. Depois de publicar

Confira o Instagram e a Página:

- O reel saiu nos dois, uma vez só em cada um.
- Saiu na Página certa, e não na Reveravit nem no perfil pessoal.
- A legenda está completa, a capa está certa e o rótulo de IA aparece.

Mande ao Rafael os **2 links** (Instagram e Facebook).

## 6. Se travar

Se o upload falhar, a conta não aparecer, faltar a opção de rótulo de IA ou o agendamento der erro:

1. Pare e não tente por outro caminho, como compartilhamento automático, outra conta ou outro app.
2. Mande ao Rafael um print ou a mensagem de erro exata, dizendo em que passo travou.

## 7. Primeiro teste

O primeiro post do caminho novo é o **teste**. Previsão: o reel de **segunda 14/12**, se for aprovado. Nele, confira com mais cuidado:

- se o destino está certo;
- se não saiu duplicado;
- se o rótulo de IA aparece.

O Metricool, ferramenta antiga, fica parado. Ninguém agenda nada nele, para não duplicar.
