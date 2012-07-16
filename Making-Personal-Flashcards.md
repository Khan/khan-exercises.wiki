It is possible to use Khan Academy to make your own flashcards with photos, but it is a little tricky.  You have to use variables to compose an image tag.  

In order to be able to load different pictures each time we load a new question, we need the ability to swap out the pathname in an image tag.  Since it isn't possible to put <var></var> inside an img tag, we need to use vars to stich together a string that is our image tag.

So let's start stiching.  Let's create a string fo the unchanging bit so the image tag.

	        <var id="IMG">"img class=flashcard src="</var>

Now let's create a variable for the changing bit of the image string. 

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

The above bit is complicated, so let's go through it step by step.  The F_NAME variable acts as your flashcard database.  It contains an array of all the flashcards.  Each element of the array contains all of the information you need for that particular flashcard.  In this case, the array contains just two elements: the path fo the flashcard picture, and the solution the flashcard.  In this case, the flashcards are plants, and the answer is the plantname.  

	        ["CreativeCommonsPlants/AlpineHoneysuckle.jpg", "Alpine Honeysuckle"],

Of course, we only want to pass one flashcard, not the whole array, so we pass the whole array into the randFromArray function.  This gives us one random flashcard from our array.  

Now let's stich everything together.  

	        <var id="IMG_STR">  
	        ( function() {
	                        
	                        var qstn =  "<"+IMG+F_NAME[0]+">";
	                       
	                        return qstn;
	                    } )()
	        
	        </var>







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
                <!-- use the form [IMAGE_PATHNAME, ANSWER] -->
	        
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
	        
	        </var>
	        
	        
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
