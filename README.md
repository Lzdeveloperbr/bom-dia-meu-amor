# Bom dia, meu amor ❤️

Experiência romântica criada especialmente para meu amor. Site estático, responsivo e publicado pelo GitHub Pages.

## Sites
- **Bom dia:** https://lzdeveloperbr.github.io/bom-dia-meu-amor/
- **Boa noite:** https://lzdeveloperbr.github.io/bom-dia-meu-amor/boa-noite.html
- **Bom dia 3D:** https://lzdeveloperbr.github.io/bom-dia-meu-amor/bom-dia-3d.html
- **Pra você:** https://lzdeveloperbr.github.io/bom-dia-meu-amor/pra-voce.html

## Experiência de bom dia
- Abertura cinematográfica, céu estrelado, partículas e animações delicadas.
- Rosa interativa, jardim onde é possível plantar e regar flores.
- Música do YouTube com tentativa de reprodução automática (o navegador pode exigir um toque para liberar o som).
- Carta romântica e contador desde **17/11/2024**.
- Linha do tempo, mensagens diárias, abraço virtual e oração.
- Poção de carinho com mensagens mágicas diferentes.
- Galeria para adicionar até 6 fotos diretamente pelo celular.
- Fotos adicionadas ficam armazenadas localmente no navegador/aparelho; não são enviadas ao GitHub nem a um servidor.
- Botão para compartilhar o link do site.
- Barra de progresso de leitura, atalhos flutuantes e layout adaptado para celular e desktop.
- Respeito à preferência do sistema por movimento reduzido.

## Nova experiência de boa noite
A página `boa-noite.html` é uma experiência noturna independente, com:
- Céu estrelado animado, lua interativa e visual noturno responsivo.
- Carta personalizada para meu amor, com referência ao início do relacionamento em **17/11/2024**.
- Exercício opcional de respiração guiada para desacelerar antes de dormir.
- Oração inspirada no Salmo 4:8.
- Abraço virtual, beijo de boa noite e chuva delicada de corações.
- Manifesto PWA, ícone próprio e cache básico para reabrir a página quando estiver offline depois da primeira visita.

### Instalar no celular
1. Abra o link **Boa noite** no Chrome.
2. Toque no menu de três pontinhos.
3. Escolha **Instalar app** ou **Adicionar à tela inicial** (o texto pode variar).
4. Confirme. O ícone e o nome “Boa noite ♡” serão usados quando o navegador oferecer suporte à instalação.

O PWA e o cache offline dependem de o site estar publicado em HTTPS pelo GitHub Pages. A página não força reprodução de música: navegadores móveis normalmente bloqueiam áudio automático sem interação.

## Como adicionar fotos na página de bom dia
1. Abra o site no aparelho em que deseja guardar as fotos.
2. Vá até **Memórias** e toque em **Adicionar nossas fotos**.
3. Escolha até 6 imagens. Elas serão redimensionadas e guardadas no armazenamento local do navegador.
4. Para remover uma imagem, toque no **×** sobre ela. O botão **Limpar fotos adicionadas** limpa toda a galeria local.

As fotos ficam salvas apenas naquele navegador e aparelho. Se limpar os dados do navegador ou trocar de aparelho, será necessário adicioná-las novamente.

## Personalização
O conteúdo de bom dia está em `index.html`; a experiência noturna está em `boa-noite.html`. A data do relacionamento está definida em cada página como **17/11/2024**.

## Publicação
As alterações na branch `main` são publicadas pelo GitHub Pages/GitHub Actions. Aguarde a conclusão do workflow e atualize a página para conferir a nova versão.


## Atualização visual — experiência noturna imersiva
A página de boa noite foi ampliada com animações 3D em CSS, coração 3D interativo, cards com efeito de inclinação, toca-discos animado e música “Perfect”, de Ed Sheeran, incorporada pelo YouTube após toque do usuário, poema original, constelação de desejos clicáveis, carta-surpresa em envelope animado, promessas de carinho e oração ampliada pelo relacionamento. O player depende do YouTube e da conexão; o navegador pode bloquear reprodução automática até a pessoa tocar em reproduzir.

## Bom dia 3D
A página `bom-dia-3d.html` é uma experiência independente que vai do amanhecer à noite:
- Abertura "Psiu… acorda, amor" com música de caixinha gerada no navegador.
- Milhares de partículas 3D (Three.js) que formam coração, os dias de namoro, "Bom dia", galáxia, infinito, "Eu te amo" e "Pra sempre".
- Contador com efeito de virada, próximo mesversário e marcos do namoro desde **17/11/2024**.
- Mensagem do dia digitada, raspadinha com vale-presente, álbum 3D de polaroids, 16 motivos, cartas "Abra quando…", carta em envelope e coração para segurar no final.
- Fotos adicionadas ficam salvas só no aparelho (IndexedDB).

## Pra você
A página `pra-voce.html` é uma carta de desculpas que vai da noite ao amanhecer:
- Abertura com um laço de fio vermelho que se estica ao tocar, e música de caixinha gerada no navegador.
- Rascunhos riscados, um "me desculpa, mas" que apaga o "mas" e a lenda do fio vermelho, que se embola e vira um coração conforme a página desce.
- Palavras que se transformam ao toque, contador desde **17/11/2024**, promessas e um botão para segurar e dar o nó no fio.
- O fio só é redesenhado enquanto a página rola, e as batidas do coração são feitas em CSS, para rodar leve em celulares mais simples.
- O `sw.js` deixa essa página fora do cache, para que alterações cheguem na hora.
