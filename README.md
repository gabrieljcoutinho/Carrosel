# Estrutura de um carrossel de imagens centralizado na tela.

O componente exibe quatro imagens de carros e utiliza inputs do tipo radio para controlar qual slide está visível.

O funcionamento ocorre da seguinte forma:

- Todos os slides ficam alinhados horizontalmente
- Apenas um slide é mostrado por vez
- O CSS move o conjunto de slides alterando a margem conforme o radio selecionado

Há dois tipos de navegação:

1. Navegação manual  
   Pequenos botões permitem selecionar um slide específico.

2. Navegação automática  
   Um script altera o radio ativo em intervalos regulares, criando a troca automática de imagens.

O JavaScript:

- Alterna entre os quatro slides
- Troca a cada 3 segundos
- Reinicia o ciclo após o último slide

O CSS define:

- Área fixa do carrossel
- Corte de overflow (apenas uma imagem visível)
- Transições suaves entre slides
- Indicadores visuais de slide ativo

O resultado é um slider animado de imagens, com rotação automática e controle manual, sem uso de bibliotecas externas.

 <img width="1119" height="561" alt="Image" src="https://github.com/user-attachments/assets/3264af79-0dd6-4c67-8448-e79509bde6a6" />
