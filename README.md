# Detetive De Playlists

Projeto Avaliativo de **Lógica para Ciências da Computação** em Prolog.

**Orientador:** Allanyo Antônio Silva Santos.

**Autores:** Eduardo Sampaio e Luiz Henrique.

---

## 1. Descrição do sistema

Este sistema recomenda **playlists** com informações que o usuário passa: o **humor**, a **atividade** que vai fazer, o **horário do dia**, o **gênero** preferido e a **quantidade de músicas** desejada.

O conhecimento do sistema consta em **fatos** (músicas, artistas, gêneros, humores, atividades, horários e associações entre eles). As **regras** classificam as músicas e verificam se cada uma combina com o contexto do usuário. Com isso, o algoritmo monta a playlist, e predicados mostram o resultado de forma legível.

Cada momento pede um tipo de música diferente, e o humor também muda o que queremos ouvir. O sistema usa lógica para encontrar as músicas certas para cada situação.

---

## 2. Como executar

É necessário ter o SWI-Prolog ou semelhante instalado. Abrir o arquivo **.pl** no interpretador e compilar.

Após compilar, no terminal do Prolog, digite `ajuda.` para ver as consultas disponíveis e `opcoes.` para ver os valores aceitos (humores, atividades, horários, gêneros, idiomas e artistas).

---

## 3. Base de conhecimento

| Fato | Descrição | Quantidade |
|---|---|---|
| `musica/9` | Id, título, artista, gênero, ano, idioma, ritmo, energia e clima | 100 |
| `artista/3` | Nome, país de origem e gênero principal | 32 |
| `genero/2` | Nome do gênero e a família a que pertence | 21 |
| `idioma/2` | Idioma da letra e região (inclui `instrumental`) | 4 |
| `ritmo/2` | Ritmo e BPM médio (70, 100 e 130) | 3 |
| `humor/3` | Humor, energia e clima que combinam com ele | 8 |
| `atividade/3` | Atividade, energia e ritmo adequados | 9 |
| `horario/2` | Período do dia e energia mais adequada | 4 |
| `humor_combina_genero/2` | Gêneros típicos de cada humor | 44 |
| `atividade_combina_genero/2` | Gêneros típicos de cada atividade | 50 |
| `genero_similar/2` | Pares de gêneros parecidos (relação simétrica) | 40 |

O catálogo reúne músicas brasileiras, internacionais, latinas e instrumentais, de 21 gêneros.

## 4. Regras lógicas

O código tem mais de 30 regras, organizadas em quatro grupos.

### 4.1 Regras de classificação (recebem o id de uma música)

| Regra | O que verifica |
|---|---|
| `energetica/1`, `calma/1`, `energia_media/1` | Nível de energia da música |
| `acelerada/1`, `lenta/1` | Ritmo da música |
| `alegre/1`, `melancolica/1`, `romantica/1`, `motivacional/1` | Clima da música |
| `recente/1`, `intermediaria/1`, `antiga/1` | Época: de 2010 em diante, de 2000 a 2009 e antes de 2000 |
| `instrumental/1` | Música sem letra |
| `hit_recente/1` | Recente e energética |
| `trilha_de_foco/1` | Instrumental e calma |
| `serenata/1` | Romântica e calma |
| `brasileira/1` | O artista é do Brasil |
| `bpm_da_musica/2` | BPM médio do ritmo da música |

### 4.2 Regras de compatibilidade (ligam a música ao contexto do usuário)

| Regra | Condição |
|---|---|
| `combina_humor/2` | A música tem a energia e o clima que o humor pede |
| `humor_ideal/2` | `combina_humor` e o gênero é típico daquele humor |
| `combina_atividade/2` | A energia combina com a atividade e o ritmo também combina ou o gênero é típico da atividade |
| `combina_horario/2` | A música tem a energia mais adequada para o período do dia |
| `do_genero/2`, `da_familia/2`, `do_artista/2`, `no_idioma/2` | Filtros por gênero, família de gêneros, artista e idioma |

### 4.3 Regras de recomendação

| Regra | Condição |
|---|---|
| `recomendar/5` | Combina com humor, atividade, horário e pertence ao gênero |
| `recomendar_ideal/4` | Usa `humor_ideal`, além de atividade e horário |
| `recomendar_da_familia/5` | Como `recomendar/5`, mas filtra pela família do gênero |
| `musica_similar/2` | A música é de um gênero parecido com o informado |
| `recomendar_similar/5` | Recomendação combinada aceitando gêneros parecidos |

### 4.4 Montagem da playlist

A regra `playlist/6` monta a lista em **quatro níveis**, do mais exigente ao mais flexível:

1. músicas que combinam com humor, atividade, horário e gênero;
2. o mesmo contexto, mas de gêneros parecidos ao escolhido;
3. plano B: humor, atividade e gênero, sem exigir o horário;
4. plano B: apenas humor e gênero.

Os níveis são juntados nessa ordem e as repetidas são removidas (`list_to_set/2`), então as melhores músicas ficam na frente. O predicado recursivo `primeiros_ids/3` guarda só as `N` primeiras, e cada id é trocado pelo título da música. Se a playlist sair menor que o pedido, o sistema avisa.

---

## 5. Predicados de consulta

| Consulta | O que faz |
|---|---|
| `ajuda.` | Mostra as consultas disponíveis |
| `opcoes.` | Mostra os valores aceitos (humores, atividades, horários, gêneros, idiomas, artistas) |
| `recomendar_playlist(Humor, Atividade, Horario, Genero).` | Playlist de 5 músicas |
| `recomendar_playlist(Humor, Atividade, Horario, Genero, N).` | Playlist de `N` músicas |
| `listar_por_genero(Genero).` | Músicas de um gênero |
| `listar_por_idioma(Idioma).` | Músicas de um idioma |
| `listar_por_artista(Artista).` | Músicas de um artista |
| `musicas_do_humor(Humor).` | Músicas que combinam com o humor |
| `musicas_da_atividade(Atividade).` | Músicas que combinam com a atividade |
| `musicas_do_horario(Periodo).` | Músicas que combinam com o período do dia |
| `generos_parecidos(Genero).` | Gêneros parecidos com o informado |

As regras também podem ser consultadas diretamente, como por exemplo: `humor_ideal(m05, romantico).` ou `trilha_de_foco(Id).`

---

## 6. Exemplos de consultas

Os resultados abaixo foram obtidos executando o código no SWI-Prolog.

### 1: recomendar_playlist(animado,treino,tarde,pop).

```prolog
1. show_das_poderosas - anitta
2. vai_malandra - anitta
3. blinding_lights - the_weeknd
4. despecha - rosalia
5. get_lucky - daft_punk
```

### 2: recomendar_playlist(animado,festa,tarde,pop,8).

```prolog
Aviso: a playlist veio menor que o pedido.
1. show_das_poderosas - anitta
2. vai_malandra - anitta
3. blinding_lights - the_weeknd
4. hips_dont_lie - shakira
5. despecha - rosalia
6. la_bicicleta - shakira
7. con_altura - rosalia
```

### 3: recomendar_playlist(triste, relaxar, noite, mpb, 5).

```prolog
Aviso: a playlist veio menor que o pedido.
1. as_rosas_nao_falam - cartola
2. o_mundo_e_um_moinho - cartola
3. acontece - cartola
4. asa_branca - luiz_gonzaga
```

### 4: recomendar_playlist(feliz, treino, tarde, pop, 5).

```prolog
Aviso: a playlist veio menor que o pedido.
1. girl_from_rio - anitta
```

### 5: listar_por_idioma(instrumental).

```prolog
1. veridis_quo - daft_punk
2. so_what - miles_davis
3. blue_in_green - miles_davis
4. fur_elise - beethoven
5. sonata_ao_luar - beethoven
6. all_blues - miles_davis
7. round_about_midnight - miles_davis
8. quinta_sinfonia - beethoven
9. aruarian_dance - nujabes
```

### 6: humor_ideal(m34, romantico).

```prolog
false.
```

### 7: recomendar_playlist(animado, treino, tarde, rok, 5).

```prolog
Pedido invalido. Digite opcoes. para ver os valores aceitos (N deve ser inteiro positivo).
```

## 7. Limitações

- Humor, atividade e horário exigem a mesma energia, então alguns pedidos voltam menores;
- Os atributos de energia, ritmo e clima de cada música são classificações subjetivas;
- A base tem 100 músicas, e alguns gêneros têm poucas.
