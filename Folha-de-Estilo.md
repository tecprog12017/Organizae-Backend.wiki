------------------------------------

| Versão | Data | Editor | Motivo da Edição |
| ------ | ---- | ------ | ---------------- |
| 1.0 | 19/03/2017 | Fabíola Malta | Criando a folha de estilo |
| 1.1 | 19/03/2017 | Fabíola Malta | Atualizando o sumário |
------------------------------------

## Sumário

* 1 [Introdução](https://github.com/tecprog12017/Organizae-Backend/wiki/Folha-de-Estilo#1-introdu%C3%A7%C3%A3o)
* 2 [Padrões de Estilo](https://github.com/tecprog12017/Organizae-Backend/wiki/Folha-de-Estilo#2-padr%C3%B5es-de-estilo)
  - 2.1 [Padrões Gerais](https://github.com/tecprog12017/Organizae-Backend/wiki/Folha-de-Estilo#21-padr%C3%B5es-gerais)
  - 2.2 [Padrões para node.js](https://github.com/tecprog12017/Organizae-Backend/wiki/Folha-de-Estilo#22-padr%C3%B5es-para-nodejs)

## 1. Introdução

  Este documento tem como objetivo definir uma folha de estilo a ser usada pelos desenvolvedores do software _Organizaê_, de maneira a definir um padrão a ser utilizado no código. Voltado para o backend da aplicação, este documento irá definir padrões a serem utilizados em arquivos **JavaScript** (node.js).

## 2. Padrões de Estilo

## 2.1 Padrões Gerais
  Os padrões gerais podem ser observados nesse [link](https://github.com/tecprog12017/Organizae-Frontend/wiki/Folha-de-Estilo#21-padr%C3%B5es-gerais).

## 2.2 Padrões para node.js

Foi definido pelo grupo que se utilizaria os padrões JavaScript sugeridos pelo Felix Geisendörfer e disponível no [github](https://github.com/felixge/node-style-guide). Os seguintes padrões devem ser seguidos e respeitados.

### Condicionais

* **2.2.1** Deve se utilizar o operador ===

* **2.2.2** O operador ternário deve ser quebrado em três linhas

### Funções

* **2.2.3** Deve se nomear as closures

Exemplos:

**Correto**

```
    req.on('end', function onEnd() {
      console.log('winning');
    });
```

**Incorreto**

```
    req.on('end', function() {
      console.log('losing');
    });
```

* **2.2.4** Não deve se alinhar as closures

**Correto**

```
    setTimeout(function() {
      client.connect(afterConnect);
    }, 1000);
 
    function afterConnect() {
       console.log('winning');
    }
```

**Incorreto**

```
    setTimeout(function() {
      client.connect(function() {
        console.log('losing');
      });
    }, 1000);
```
