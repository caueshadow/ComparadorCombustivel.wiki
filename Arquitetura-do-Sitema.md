O sistema utiliza o padrão de desing *Model View Controler (MVC)*. Divido em três camadas:

## Aplicação ( View)
Responsável pelo desenvolvimento do menu, exibido ao usuário, utilizando a linguagem C#.

## Controle (Controller)
A camada que é responsável pela comunicação entre o usuário e o software é de extrema importância. Nesta camada, são implementadas todas as regras e validações de dados. Essas regras e validações são fundamentais para garantir que os dados sejam corretos e confiáveis. Sem elas, o software pode funcionar de maneira imprevisível ou produzir resultados imprecisos. 

## Modelo (Model)
Responsável por gerenciar e controlar os dados e como eles se comportam dentro das funções e lógica do software. É o detentor de dados que recebe informações do *Controller,* e verifica se estão de acordo com o desejado.

A imagem a seguir, mostra um exemplo da comunicação entre as camadas. O usuário se comunica com a interface gráfica, que é a camada *View.* A interface gráfica se comunica com um intermediário, que é o *Controller*, e este se comunica com o *Model*, que executa as regras do sistema.

![image](https://github.com/caueshadow/ComparadorCombustivel/assets/160976017/4be9260a-9350-4c82-b9fa-4861f64b6a83)
