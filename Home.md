<h1>Realitzar consultes a una Api</h1>

<p>A continuació especificaré les funcionalitats de la API per a que es puguin realitzar peticions correctament</p>

<p>Hi ha les següents crides:</p>

<ul>
  <li>http://127.0.0.1:8000/api/posts</li>
  <li>http://127.0.0.1:8000/api/posts/id_que_volguem_consultar</li>
  <li>http://127.0.0.1:8000/api/posts/download/id_de_la_dada_json_que_volguem_descarregar</li>
  <li>http://127.0.0.1:8000/api/posts/mostrar/la_clau_que_filtra_la_consulta</li>
</ul>

<h2>Obtenir tots els datasets</h2>
<a href="https://github.com/silalal/ApiSilvia/blob/main/app/Http/Controllers/PostController.php#L17">La funció que retorna tots els valors</a>
<table>
   <tr>
      <th>Petició</th>
      <th>Resultat</th>
   </tr>
   <tr>
      <td>http://127.0.0.1:8000/api/posts</td>
      <td>Un llistat de tots els datasets de la base de dades</td>
   </tr>
</table>

<h2>Obtenir un dataset passant-li una ID en concret</h2>
<a href="https://github.com/silalal/ApiSilvia/blob/main/app/Http/Controllers/PostController.php#L50">La funció que retorna el valor amb la id</a>
<table>
   <tr>
      <th>Petició</th>
      <th>Resultat</th>
   </tr>
   <tr>
      <td>http://127.0.0.1:8000/api/posts/id_que_volguem_consultar</td>
      <td>Mostra el dataset que coincideix amb la ID que li hagim passat</td>
   </tr>
</table>


<h2>Descarregar dataset en format JSON</h2>
<p>Per poder descarregar el archiu en format JSON caldrà posar la URL al navegador</p>
<a href="https://github.com/silalal/ApiSilvia/blob/main/app/Http/Controllers/PostController.php#L94">La funció que descarrega el json</a>
<table>
   <tr>
      <th>Petició</th>
      <th>Resultat</th>
   </tr>
   <tr>
      <td>http://127.0.0.1:8000/api/posts/download/id_de_la_dada_json_que_volguem_descarregar</td>
      <td>Descarrega el archiu json</td>
   </tr>
</table>


<h2>Obtenir una dada en concret passan-li una clau</h2>

<a href="https://github.com/silalal/ApiSilvia/blob/main/app/Http/Controllers/PostController.php#L56">La funció que retorna la dada en concret</a>

<table>
   <tr>
      <th>Petició</th>
      <th>Resultat</th>
   </tr>
   <tr>
      <td>http://127.0.0.1:8000/api/posts/mostrar/la_clau_que_filtra_la_consulta</td>
      <td>Retorna una dada en concret, per exemple li passem el preu de l'alquiler i et retorna el nom del barri</td>
   </tr>
</table>

