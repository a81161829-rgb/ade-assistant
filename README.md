
 speech.onend = function(){
  robot.classList.remove('talking');
 };

 speechSynthesis.speak(speech);
});

document.getElementById('sleep')
.addEventListener('click',function(){
 if(robot.dataset.mood === 'sleep'){
  setMood('happy');
  statusText.textContent = 'Uyandım! 🩷';
 }else{
  setMood('sleep');
  statusText.textContent = 'Biraz dinleniyorum...';
 }
});

setTimeout(function(){
 setMood('happy');
},800);
</script>

</body>
</html>

