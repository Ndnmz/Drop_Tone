# DROP TONE

**Real-Time Guitar & Bass Pitch Shifter**

> Change Your Tuning. Keep Your Tone.

## Sobre o projeto

O **DROP TONE** é um projeto de software desenvolvido em Python com o objetivo de permitir a alteração digital da afinação de guitarras e baixos elétricos em tempo real.

A proposta é capturar o sinal de áudio do instrumento, processá-lo digitalmente e reproduzi-lo com uma afinação diferente, sem a necessidade de alterar fisicamente as cordas ou utilizar outra afinação no instrumento.

O objetivo é desenvolver uma ferramenta que permita ao músico experimentar diferentes afinações, como Drop D, Drop C, Drop B e outras, mantendo seu instrumento na afinação original.

O projeto também busca explorar conceitos de processamento digital de sinais (DSP), processamento de áudio em tempo real e desenvolvimento de interfaces gráficas.

**Status:** Em desenvolvimento.

## Funcionalidades planejadas

- Captura de áudio de guitarra e baixo.
- Processamento de áudio em tempo real.
- Alteração digital de afinação (Pitch Shifting).
- Seleção de diferentes afinações.
- Reprodução do áudio processado.
- Interface gráfica para controle das configurações.
- Otimização para reduzir a latência durante a execução.

## Requisitos de hardware

Para utilizar o DROP TONE, será necessário:

- **Computador:** Windows 10 ou Windows 11.
- **Guitarra ou baixo elétrico:** instrumento utilizado como fonte de áudio.
- **Interface de áudio:** equipamento responsável por enviar o sinal do instrumento ao computador.
- **Cabo USB:** para conectar a interface de áudio ao computador.
- **Cabo P10:** para conectar o instrumento à interface de áudio.
- **Fone de ouvido ou caixas de áudio:** para monitorar o som processado.

### Equipamentos compatíveis

O projeto pretende utilizar interfaces de áudio USB convencionais.

Como equipamento inicial de desenvolvimento, será utilizado o **Cuvave Cube Baby**, que possui conexão USB e recursos de interface de áudio.

Outras interfaces poderão ser utilizadas, desde que disponibilizem entrada e saída de áudio compatíveis com o sistema.

Também será necessário configurar corretamente os dispositivos de entrada e saída de áudio do computador.

## Funcionamento do sistema

O funcionamento geral do DROP TONE seguirá este fluxo:

1. O instrumento é conectado à interface de áudio.
2. A interface envia o sinal de áudio ao computador por USB.
3. O DROP TONE captura o áudio recebido.
4. O sistema realiza o processamento digital para modificar a afinação.
5. O áudio processado é enviado para a saída de áudio.
6. O usuário escuta o resultado por meio de um fone ou sistema de som.
