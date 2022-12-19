## HTML 
```
<nav>
                 <button class="dropdown-nav">Menu</button>
            
            <div id="dropdown" class="dropdown-content">
              <ul class="dropdown-main">
              <li><a href="richtlijnen.html">Richtlijnen</a></li>
              <li><a href="kennisbank.html">Kennisbank</a></li>
              <ul class="dropdow-sub">
              <li><a href="kennisbank-redactie.html">Redactie</a></li>
              <li><a href="kennisbank-techniek.html">Techniek</a></li>
              <li><a href="kennisbank-vormgeving.html">Vormgeving</a></li>
          </ul>
          <li><a href="contact.html">Contact</a></li>
              </ul>
          </div>
        </nav>
```

## CSS 
```

/* Nav */

nav > .subnav {
    display: flex;
    justify-content: space-between;
}
  
.dropdown-nav {
    font-size: 1em;
    position: relative;
    height: 40px;
    width: 80px;
    border: 1px solid black;
    background-color: white;
    border-radius: 7px;
    cursor: pointer;
}
  
.dropdown-content {
    opacity: 0;
    right: 1rem;
    position: absolute;
    background-color: white;
    width: 90vw;
    border-radius: 10px;
    box-shadow: 0 2px 5px 0 rgba(0, 0, 0, .5);
    z-index: 1;
    transform: translateY(-10px);
    pointer-events: none;
    padding: 10px;
    transition: opacity 150ms ease-in-out, transform 150ms ease-in-out;
}
.dropdown-content li:hover {
    background-color: rgba(0, 0, 0, .1);
    padding: 0;
}
.dropdown-content a {
    color: black;
    padding: 12px 16px;
    text-decoration: none;
    display: block;
    font-size: 1rem;
    font-family: var(--font-fira-sans2);
    font-weight: 500;
    font-style: normal;
}

#dropdown > ul {
    padding-left: 0px;
    text-align: left;
}

#dropdown > li {
    padding-left: 0px;
    text-align: left;
}

.dropdown-content > ul {
    list-style: none;
}


ul.dropdown-main li::before {
    width: auto;
}

.show {
    opacity: 1;
    z-index: 2;
    transform: translateY(10px);
    pointer-events: auto;
    text-align: center;
    top: 10vh;
    width: 90vw;
    right: 1em;
    border-radius: 10px;
    padding: 10px;
}
```

## Javascript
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