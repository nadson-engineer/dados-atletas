# Projeto Atleta

Este projeto implementa uma **classe `Atleta` em JavaScript** para gerenciar informações de atletas e realizar cálculos importantes, como categoria, IMC e média válida das notas. É ideal para aplicações de competições, treinamentos e sistemas de avaliação esportiva.

---

## Funcionalidades

A classe `Atleta` possui os seguintes **atributos**:

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| `nome`   | string | Nome completo do atleta |
| `idade`  | number | Idade do atleta em anos |
| `peso`   | number | Peso do atleta em kg |
| `altura` | number | Altura do atleta em metros |
| `notas`  | number[] | Array contendo as notas do atleta |

### Métodos principais

1. **`calculaCategoria()`**  
   Retorna a categoria do atleta de acordo com a idade:  

   | Idade (anos) | Categoria |
   |--------------|-----------|
   | 9 a 11       | Infantil  |
   | 12 a 13      | Juvenil   |
   | 14 a 15      | Intermediário |
   | 16 a 30      | Adulto    |
   | Outros       | Demais idades |

2. **`calculaIMC()`**  
   Calcula o **Índice de Massa Corporal (IMC)** do atleta:  


3. **`calculaMediaValida()`**  
Calcula a **média das notas** do atleta, **removendo a menor e a maior nota**.  
- Ordena as notas em ordem crescente  
- Remove o primeiro (menor) e último (maior) índice  
- Calcula a média das notas restantes  

4. **`obtemNomeAtleta()`**  
Retorna o nome do atleta.  

5. **`obtemIdadeAtleta()`**  
Retorna a idade do atleta.  

6. **`obtemPesoAtleta()`**  
Retorna o peso do atleta.  

7. **`obtemNotasAtleta()`**  
Retorna o array de notas do atleta.  

8. **`obtemCategoria()`**  
Retorna a categoria do atleta (chama `calculaCategoria`).  

9. **`obtemIMC()`**  
Retorna o IMC do atleta (chama `calculaIMC`).  

10. **`obtemMediaValida()`**  
 Retorna a média válida do atleta (chama `calculaMediaValida`).  

---

## Exemplo de uso

```javascript
const atleta = new Atleta("Cesar Abascal", 30, 80, 1.70, [10, 9.34, 8.42, 10, 7.88]);

console.log("Nome:", atleta.obtemNomeAtleta());          // Cesar Abascal
console.log("Idade:", atleta.obtemIdadeAtleta());        // 30
console.log("Peso:", atleta.obtemPesoAtleta());          // 80
console.log("Notas:", atleta.obtemNotasAtleta());        // [10, 9.34, 8.42, 10, 7.88]

console.log("Categoria:", atleta.obtemCategoria());      // adulto
console.log("IMC:", atleta.obtemIMC().toFixed(2));       // 27.68
console.log("Média válida:", atleta.obtemMediaValida()); // média das notas do meio
