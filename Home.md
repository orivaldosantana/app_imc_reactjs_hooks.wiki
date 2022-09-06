# Aplicativo IMC

Este aplicativo foi desenvolvido para demonstrar a aplicação de alguns conceitos de ReactJS para construir um aplicativo que calcula o Índice de Massa Corporal (IMC). 

## Estrutura do Aplicativo

Organização dos componentes do aplicativo. 

Principal:
- Um Display: recebe o resultado do cálculo do IMC
  Pode usar uma função local passada para o componente formulário para 
  atualizar o estado a ser apresentado no display 
- Um Formulário: coleta os dados digitados pelo usuário 
  Possui entrada para a massa e a altura; 
- Um cabeçalho: apenas para exibir nome do Aplicativo. 

Considerações: 
- Usar o evento _onChange_ para atualizar os dados do formulário 
- Conectar a função que trata do evento _onClick_ com a função presente no APP principal que atualizar o display 

## Vídeos 
* Introdução sobre o Projeto didático IMC com ReactJS - https://youtu.be/Oq5jueMGEUI
* Criando o componente cabeçalho do IMC - https://youtu.be/FFoncwI3rQw
* Construindo o básico do formulário com JSX e CSS - https://youtu.be/lcg9sAKxrlQ
* Acessando os campos de um formulário com _useState (Hook)_ https://youtu.be/BPiWdRVbgKA
* Função para manipular os dados do formulário e realizar o cálculo do IMC - https://youtu.be/3szh3QVxM5Q
* Recebendo o valor do IMC do componente filho - https://youtu.be/_Q8FMAcD-54
* Concluindo o APP IMC com um componente _Display_ para melhorar a visualização - https://youtu.be/gi5CNiqf0Gk


Pendentes: 
* Acessando dados de um componente filho 

# Referências 
- [_Full Modern React Tutorial_ de _The Net Ninja_](https://www.youtube.com/playlist?list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d)
- [_HTML & CSS Crash Course Tutorial_ de _The Net Ninja_](https://www.youtube.com/playlist?list=PL4cUxeGkcC9ivBf_eKCPIAYXWzLlPAm6G)
- [Código Fonte deste Projeto](Código: https://github.com/orivaldosantana/app_imc_reactjs_hooks/tree/YouTube/app-imc/src) 