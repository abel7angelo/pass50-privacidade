---
title: Política de Privacidade do Pass50+
lang: pt-BR
---

# Política de Privacidade do Pass50+

Última atualização: 25 de dezembro de 2026

O Pass50+ é um cofre de senhas. Esta política explica quais dados o aplicativo usa, onde eles ficam e quem pode vê-los. Ela vale para as versões de Android e iPhone.

**Resumo:** suas senhas ficam no seu celular, criptografadas. O desenvolvedor do Pass50+ não tem servidores, não recebe suas senhas e não coleta nenhum dado seu. Não há anúncios, rastreamento nem análise de uso.

## 1. O que você guarda no aplicativo

Nomes de contas, usuários, senhas, sites e observações que você digita ficam num arquivo do cofre, no armazenamento privado do aplicativo no seu celular. Esse arquivo é criptografado com AES-256-GCM. A chave que abre o cofre é protegida de um destes jeitos:

- **Com senha mestra:** a chave é derivada da sua senha mestra com Argon2id. A senha mestra nunca é gravada nem enviada. No Android 11 ou mais novo, se você ligar a opção **Recuperar com a conta Google**, uma cópia dessa chave também fica guardada no Google Block Store e na área protegida pelo bloqueio do aparelho (Android Keystore). Desligar a opção apaga essas cópias; a seção 6 explica o que pode sobrar no backup do Google.
- **Sem senha mestra (só Android 11 ou mais novo):** a chave fica guardada no Google Block Store da sua conta Google, criptografada de ponta a ponta pelo Google, e numa área do celular que só abre com o seu rosto, a sua digital, o seu PIN ou o seu padrão.

O desenvolvedor não tem acesso a esse arquivo, à senha mestra nem à chave.

## 2. Quando algum dado sai do celular

Só nas situações abaixo, e sempre para contas ou lugares que são seus:

- **Cópia automática na nuvem.**
  - No Android, o arquivo do cofre, já criptografado, é enviado para uma área privada do aplicativo no seu Google Drive. Essa área não aparece nos seus arquivos e só o Pass50+ a acessa.
  - No iPhone, quando essa opção existe, o arquivo vai para o seu iCloud.
  - A senha mestra e o código do Kit de Emergência nunca são enviados.
- **Login com a conta Google (Android).** Serve para acessar a área privada do Drive. O Google informa ao aplicativo o seu e-mail e o seu nome. O Pass50+ não guarda nem envia esses dados a ninguém. Ele guarda no celular só um código calculado a partir do identificador da conta, que não mostra o e-mail nem o nome, para não enviar a cópia a outra conta por engano. Desligar a cópia automática encerra esse login no aplicativo.
- **Chave do cofre no Google Block Store (Android).** No modo sem senha mestra, ou num cofre com senha mestra **se você ligar a recuperação com a conta Google**, a chave do cofre fica no Google Block Store (criptografado de ponta a ponta com o bloqueio de tela) e numa cópia local protegida pelo Android Keystore, para que você consiga recuperar o acesso neste celular ou num celular novo restaurado do seu backup do Google. O Block Store usa a conta Google configurada para o backup do aparelho, que pode ser diferente da conta escolhida para a cópia no Google Drive; o aplicativo não consegue conferir se são a mesma conta. Se você recuperar o cofre com a conta Google num celular novo, a opção continua ligada nele. Se restaurar uma cópia com a senha mestra ou o Kit, o aplicativo não liga a opção sozinho; as chaves que vieram no backup do Google continuam guardadas até o Google Drive receber o cofre deste celular, porque ainda podem ser a única forma de abrir uma cópia mais nova. Sem bloqueio de tela no celular, a chave não é enviada à nuvem e fica só no aparelho.
- **Cópia em arquivo.** No Android, o arquivo do cofre, já criptografado, é salvo na pasta Download › Pass50+ do celular. Essa pasta é compartilhada e continua lá se você desinstalar o aplicativo. No Android 10 ou anterior, qualquer aplicativo com permissão de armazenamento consegue ler os arquivos dela; no Android 11 ou mais novo, só aplicativos com permissão para acessar todos os arquivos. O arquivo continua criptografado e não abre sem a senha mestra, o Kit ou a chave guardada na sua conta. No iPhone, a cópia vai para o lugar que você escolher.
- **Kit de Emergência.** O PDF vai para o lugar que você escolher: a pasta do celular, um pendrive, o Drive, a impressora ou outro aplicativo. A partir daí, quem cuida do arquivo é você e o serviço escolhido.
- **Preenchimento automático (Android).** Ao conferir se um aplicativo pertence ao site de uma senha, o celular consulta o endereço público `/.well-known/assetlinks.json` desse site. O site fica sabendo que o seu aparelho fez a consulta, como acontece ao abrir qualquer página. Nenhuma senha é enviada nessa consulta.

O backup automático do Android fica desligado para o Pass50+, e o arquivo do cofre não passa para outro celular na transferência entre aparelhos. No iPhone, o backup do aparelho (iCloud ou computador) inclui o arquivo do cofre, que continua criptografado.

## 3. Preenchimento automático (Android)

Se você ligar o Pass50+ como serviço de preenchimento nos ajustes do celular, o Android mostra ao aplicativo a estrutura da tela de outros aplicativos e sites quando um campo de login aparece. O Pass50+ usa isso só para achar os campos de usuário e senha e descobrir qual site ou aplicativo está pedindo a senha. Tudo é feito no celular, e nada disso é guardado ou enviado.

Para o preenchimento funcionar com o cofre trancado, o Pass50+ guarda uma cópia separada das senhas no celular. Os usuários e as senhas dessa cópia são criptografados com uma chave do próprio Android:
- no cofre com senha mestra, só o seu rosto ou a sua digital abrem essa chave;
- no cofre sem senha mestra, o PIN e o padrão também valem.

Desligar o preenchimento nos Ajustes do Pass50+ apaga essa cópia.

## 4. Outros recursos do celular

- **Rosto e digital.** Quem confere é o próprio celular. O Pass50+ nunca recebe nem guarda dados biométricos.
- **Área de transferência.** Uma senha copiada é apagada sozinha depois de 30 segundos.
- **Ouvir letra por letra.** Usa a voz do próprio celular. No Android, o aplicativo escolhe só vozes geradas no aparelho, para a senha soletrada não sair dele.
- **Capturas de tela.** São bloqueadas nas telas do aplicativo.
- **Importar senhas.** O arquivo CSV exportado de outro gerenciador é lido só no celular, as senhas entram criptografadas no cofre e a cópia de trabalho é apagada. Nada é enviado. O arquivo original fica onde você o guardou, sem proteção: o aplicativo pede que você o apague.
- **Criar senha forte.** A senha é sorteada no próprio celular e só é guardada quando você salva.

## 5. Permissões

Internet, para a cópia na nuvem e a conferência de sites; biometria, para o rosto e a digital; vibração; detecção de captura de tela; e, só no Android 9 ou anterior, armazenamento, para salvar a cópia em arquivo na pasta Download. O aplicativo não pede acesso a fotos, contatos, localização, câmera ou microfone.

## 6. Como apagar seus dados

- **No celular:** desinstalar o aplicativo apaga o cofre, as preferências e a cópia do preenchimento. As cópias em arquivo da pasta Download › Pass50+ (Android) continuam lá: apague essa pasta pelo aplicativo de arquivos do celular.
- **No Google Drive:** abra o Google Drive no navegador, vá em Configurações → Gerenciar apps e use "Excluir dados ocultos do app" no Pass50+.
- **No Google Block Store:** num cofre com senha mestra, desligue em Ajustes → Recuperar com a conta Google → Desligar para apagar a chave do aparelho e do Block Store. Se a opção já estiver desligada e houver chaves vindas do backup de outro celular, elas saem quando o Google Drive receber o cofre deste celular; sem a cópia no Drive, ligue e desligue a opção para apagá-las. No modo sem senha mestra, a chave é apagada quando o cofre passa a usar senha mestra (sem recuperação ligada). Em ambos os casos, uma cópia anterior da chave pode permanecer no backup do seu celular na conta Google, de onde sai ao apagar esse backup nas configurações da conta. Enquanto existir, ela ainda abre o cofre para quem a obtiver junto com uma cópia dele: para impedir isso, troque a senha mestra depois de desligar. Cópias antigas em arquivo continuam abrindo com a chave antiga. O Google também pode manter a chave guardada depois de você desinstalar o aplicativo: desligue a opção antes de desinstalar.
- **No iCloud:** em Ajustes do iPhone → seu nome → iCloud → Gerenciar Armazenamento, apague os dados do Pass50+.

Como o desenvolvedor não recebe dados seus, não há nada a apagar do lado dele.

## 7. Crianças

O Pass50+ não é voltado a crianças e não coleta dados de ninguém, inclusive de menores.

## 8. Seus direitos (LGPD)

O desenvolvedor não coleta nem trata dados pessoais dos usuários: tudo o que você guarda fica no seu celular e nas suas contas. Os dados enviados ao Google ou à Apple seguem as políticas de privacidade dessas empresas. Para dúvidas sobre esta política, fale com o desenvolvedor pelo contato abaixo.

## 9. Mudanças nesta política

Se esta política mudar, a nova versão será publicada neste endereço, com a data de atualização no topo.

## Contato

Abel Angelo  
abelangelodev@gmail.com
