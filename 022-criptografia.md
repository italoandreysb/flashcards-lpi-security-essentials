# Elementos centrais da criptografia


### O que é encriptação?
- É o processo de transformar dados legíveis em ilegíveis por meio de algoritmos, permitindo que sejam decifrados somente com a chave correta.

### Qual é a principal finalidade do Hashing?
- Gerar uma saída de tamanho fixo, chamada de hash, utilizada principalmente para verificar a integridade dos dados.

### O que é uma função de hash e por que ela é considerada unidirecional?
- É um algoritmo criptográfico que transforma uma entrada em uma sequência de caracteres de tamanho fixo. É considerada unidirecional porque é inviável reverter o hash para obter os dados originais.

### O que é a técnica de Salt (sal) e qual é sua finalidade?
- É uma técnica que adiciona um valor aleatório à senha antes da geração do hash. Isso faz com que senhas iguais gerem hashes diferentes, dificultando ataques com tabelas pré-calculadas, conhecidas como Rainbow Tables.

### Por que o algoritmo MD5 foi descontinuado?
- Porque apresenta vulnerabilidade a ataques de colisão, que acontecem quando duas entradas diferentes geram o mesmo hash, comprometendo sua segurança.



# Parei na página 48