function blink(){
	if(document.all){
		if(document.all("processing").style.visibility == "visible"){
			document.all("processing").style.visibility = "hidden";
		}else{
			document.all("processing").style.visibility = "visible";
		}
	}else if(document.getElementById){
		if(document.getElementById("processing").style.visibility == "visible"){
			document.getElementById("processing").style.visibility = "hidden";
		}else{
			document.getElementById("processing").style.visibility = "visible";
		}
	}else{
		return;
	}
	setTimeout(blink, 800);
}
