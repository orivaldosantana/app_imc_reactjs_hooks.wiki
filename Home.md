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
* Criando o componente cabeçalho
* Formulário básico e CSS
* Acessando dados do formulário com _useState (Hook)_

Pendentes: 
* Acessando dados de um componente filho 

# Referências 
- [_Full Modern React Tutorial_ de _The Net Ninja_](https://www.youtube.com/playlist?list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d)
- [_HTML & CSS Crash Course Tutorial_ de _The Net Ninja_](https://www.youtube.com/playlist?list=PL4cUxeGkcC9ivBf_eKCPIAYXWzLlPAm6G)