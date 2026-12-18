# Verificador Android — Galaxy S10 Plus

Este repositório foi criado para documentar verificações de integridade de um
Samsung Galaxy S10 Plus usando o Android Debug Bridge (ADB).

## Estado atual

O script de verificação foi removido da branch principal.

A versão antiga executava o comando `adb` sem definir o caminho absoluto do
executável. Em determinadas configurações do Windows, isso poderia permitir que
um `adb.exe` não confiável fosse encontrado antes do ADB legítimo do Android SDK.

Por esse motivo, o script não deve ser executado a partir de cópias antigas,
downloads ou commits anteriores deste repositório.

## O que era verificado

A versão anterior tentava consultar, por meio do ADB:

- estado do Verified Boot;
- presença do comando `su`;
- modo do SELinux;
- arquivos relacionados ao Magisk;
- fingerprint da compilação do Android.

Essas consultas não são, sozinhas, uma prova definitiva de que o dispositivo é
original ou está íntegro. Um sistema modificado pode falsificar ou controlar
respostas obtidas pelo ADB.

## Situação do projeto

O verificador está em revisão. Uma nova versão só deverá ser publicada depois
de:

- localizar o ADB por um caminho confiável;
- validar o executável antes de utilizá-lo;
- evitar a execução de programas encontrados aleatoriamente no `PATH`;
- tratar corretamente erros de conexão e permissões;
- explicar as limitações dos resultados apresentados.

## Histórico

O script removido continua disponível no histórico do Git para fins de
referência, mas não faz parte da versão atual do projeto.

Criado por [@rtab886](https://github.com/rtab886) · Licença MIT
