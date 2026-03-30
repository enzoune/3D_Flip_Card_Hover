# 📇 3D Profile Flip Card

> Um componente de cartão de perfil interativo com efeito de rotação 3D ao passar o mouse (Hover), desenvolvido para treinar e demonstrar habilidades avançadas de manipulação de eixos em CSS.

## 📖 Sobre o Projeto

Este projeto consiste na construção de um **3D Flip Card** utilizando puramente HTML e CSS. A interface apresenta uma face frontal com a foto de perfil do usuário e, ao interagir com o elemento (hover), o cartão gira no eixo Y revelando uma face traseira com informações profissionais e links para redes sociais.

O principal desafio e aprendizado deste componente é a aplicação do conceito de perspectiva em 3D no navegador, garantindo uma transição fluida e ocultando a parte de trás do elemento de forma correta utilizando a propriedade `backface-visibility`.

## ✨ Destaques e Aprendizados Técnicos

* **Manipulação 3D no CSS:** Uso de propriedades como `transform: rotateY()` e `perspective` para criar o efeito de profundidade.
* **Transições Suaves:** Aplicação de `transition` para garantir que o giro do cartão seja natural e agradável à experiência do usuário.
* **Estrutura de Duas Faces:** Uso inteligente de classes (`.front-face` e `.back-face`) sobrepostas em um contêiner pai (`.wrapper`).
* **Integração de Ícones Vetoriais:** Implementação da biblioteca Font Awesome (v5.15.2) para renderização leve e escalável dos ícones de redes sociais (Facebook, Twitter, Instagram e YouTube).

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica do conteúdo.
* **CSS3:** Estilização de layout, propriedades de posicionamento absoluto/relativo e animações 3D de transformação.
* **Font Awesome:** Tipografia de ícones para os links sociais.
