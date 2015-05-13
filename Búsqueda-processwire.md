Busqueda en ProcessWire
 _func Raw
120
21
22
function buscar($termino){
 
	$q = wire(sanitizer)->text($termino); 
 
	if($q) { 
		wire(input)->whitelist('q', $q); 
		$q = wire(sanitizer)->selectorValue($q); 
		$selector = "body|title~=$q, limit=50"; 
		if(wire(user)->isLoggedin()) $selector .= ", has_parent!=2"; 
		$matches = wire(pages)->find($selector); 
 
		if($matches->count) {
			return $matches;
		} else {
			return "No hay resultados";
		}
 
	} else {
		return "Pon algún termino para buscar";
	}
 
}
 buscar Raw
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23 éste código se pega en mi carpeta servicios.php
24
	<?php 
		if($input->get->q) { 
			$encontrado = buscar($input->get->q); 
			foreach($encontrado as $match){
				echo $match->title. "<br>";
			}
		}
	?>
 
	<div class="container">
		<h1> buscar </h1>
 
	    <div class="row">
	        <div class="col-md-offset-5 col-md-3">
 
			    <form action='./' method='get'>
			        <input type='text' name='q' />
			        <input type='submit' name='submit' value='Buscar' />
			    </form>
	        
	        </div>
	    </div>
 
	</div>
