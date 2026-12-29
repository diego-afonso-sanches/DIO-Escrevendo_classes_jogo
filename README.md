# Desafio DIO - Escrevendo as Classes de um Jogo

Projeto desenvolvido para o desafio de lógica de programação da [Digital Innovation One (DIO)](https://www.dio.me/).

O programa demonstra o uso de classes em JavaScript para representar heróis de um jogo e determinar o tipo de ataque de acordo com a classe escolhida.

## Tecnologias

- JavaScript
- Node.js

## Funcionalidades

- Representação de um herói com nome, idade e tipo
- Ataques personalizados por tipo de herói
- Tratamento para tipos não cadastrados

## Tipos de herói

| Tipo | Ataque |
| --- | --- |
| Mago | Magia |
| Guerreiro | Espada |
| Monge | Artes marciais |
| Ninja | Shuriken |

Qualquer outro tipo utiliza a mensagem `ataque desconhecido`.

## Como executar

1. Certifique-se de que o [Node.js](https://nodejs.org/) está instalado.
2. Clone este repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

3. Acesse a pasta do projeto:

```bash
cd seu-repositorio
```

4. Execute o arquivo:

```bash
node index.js
```

## Estrutura do código

A classe `Heroi` recebe `nome`, `idade` e `tipo` no construtor:

```javascript
class Heroi {
    constructor(nome, idade, tipo) {
        this.nome = nome;
        this.idade = idade;
        this.tipo = tipo;
    }
}
```

O método `atacar()` verifica o tipo do herói e seleciona o ataque correspondente:

```javascript
const mago = new Heroi("Gandalf", 150, "mago");
mago.atacar();
// O mago atacou usando magia.
```

## Autor

Projeto criado como parte do desafio da DIO.