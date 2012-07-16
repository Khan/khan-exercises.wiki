	<!DOCTYPE html> 
	<html data-require="math graphie graphie-helpers">
	<head>
	    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
	    <title>Identifying Berry Plants</title>
	    <script src="../khan-exercise.js"></script>
	</head>
	<body>
	    <div class="exercise">
	    <div class="vars" >
	    	
		
	        
	        <var id="IMG">"img class=flashcard src="</var>
	        
	        <var id="F_NAME">randFromArray([
	        ["CreativeCommonsPlants/AlpineHoneysuckle.jpg", "Alpine Honeysuckle"],
	 		["CreativeCommonsPlants/CelandinePoppy.jpg","Celandine Poppy"],
	        ["CreativeCommonsPlants/Comandra.jpg","Comandra"],
			["CreativeCommonsPlants/CommonFalseSolomonsSeal.jpg","Common False Solomon's Seal"],
			["CreativeCommonsPlants/EasternPoisonIvy.jpg","Eastern Poison Ivy"],
			["CreativeCommonsPlants/Jimsonweed.jpg","Jimsonweed"],
			["CreativeCommonsPlants/Passionflower.jpg","Passionflower"],
			["CreativeCommonsPlants/StarryFalseSolomonsSeal.jpg","Starry False Solomon's Seal"],
			["CreativeCommonsPlants/Yucca.jpg","Yucca"],
	        
	        
	        ])</var>
	        
	        
	        <var id="IMG_STR">  
	        ( function() {
	                        
	                        var qstn =  "<"+IMG+F_NAME[0]+">";
	                       
	                        return qstn;
	                    } )()
	        
	        </var>.  
	        
	        
	    </div>
	
	    <div class="problems">
	        <div>
	        	<div class="question">
	                <p><var>IMG_STR</var></p>
	            </div>
	            
	            <div class="solution" data-type="text"><var>F_NAME[1]</var></div>
	            <div class="hints">
	            <p>Plant Name: <var>F_NAME[1]</var>
	
				</p>
	            
	            </div>
	            
	        </div>
	    
	        
	    </div>
	    </div>
	</body>
	</html>
