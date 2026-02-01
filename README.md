html{
   scroll-behavior:smooth;
   /* Skip link */
.skip-link {
   position:absolute;
        top:-50px;
       left:10px;
 background:white;
    padding: 8px;
     border:2px solid black;
     text-decoration:none;
  }

.skip-link:focus{
      top:10px;
      }

/* Menu */
nav{
   background:burlywood;
   padding:20px;
   }

nav ol {text-align:center;
       color:brown;
       font-weight:bold;
       font-size:40px;
}

nav ul {list-style:none;
           padding:0;
}

nav li {
        display:inline;
   margin-right:20px;
}

nav a {
  color:brown;
  font-weight:bold;
  text-decoration:none;
}

nav a:hover{
  text-decoration:underline;
}

/* Sections */
section {
   display:none;
}

.section.visible{
display:block;
}

/* Titres */
h1{
   color:brown;
   }

/* GRID */
.grid{
     display: grid;
     grid-template-columns: 40% 40%;
     justify-content: center;
     gap: 20px;
     background:pink
     padding: 20px;
}

.grid img {
   width: 100%;
}

/* FLEX */
.flex{
      display: flex;
      flex-wrap: wrap;
      justify-content:center;
      background:pink
      padding: 20px;
}

.flex img{
      width:200px;
      margin:10px;
}

/* Footer */
footer{
   text-align:center;
   background:brown;
   color:burlywood;
   padding:15px;
   margin-top:20px;
   }
