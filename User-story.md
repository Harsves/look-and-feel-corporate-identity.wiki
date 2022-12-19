Bij het gebrek aan goede user stories ben ik gewoon verder gegaan met wat ik mee bezig was. Informatie aanvullen en de website tweaken. Ik heb het menu werkent gemaakt en binnenkort ga ik hem afmaken. 

```
const menu = document.querySelector('.dropdown-content')
const btn = document.querySelector('.dropdown-nav')

btn.addEventListener('click', (e)=> {
  
 menu.classList.toggle('show')
  e.stopPropagation()
})

document.addEventListener('click', (e)=> {
  if(e.target.closest('.dropdown-content')) return 
  menu.classList.remove('show')
})
```