<!DOCTYPE HTML>
<html>
    <head>
        <meta charset="utf-8" /> 
        <link rel="stylesheet" href="less4.css" />
    </head>
    <style>
     ol { 
          list-style-type: upper-roman;
     }
     ul li {
        list-style-image: url(one.png); 
        padding-left: 10px;
     }  
     #ls {
        width: 250px;
        background-color: #ffccff; 
     }
     #list1 { 
        ist-style-position: inside; 
    } 
    #list2 { 
        list-style-position: outside; 
    }    
    </style>
    <body>
        <p>Первый список:</p>
        <ol>
            <li>Пункт</li>
            <li>Еще один пункт</li>
            <li>Предпоследний пункт</li> 
            <li>Вложенный список
                <ul>
                    <li>Пункт</li>
                    <li>Еще один пункт</li> 
                    <li>Последний пункт</li> 
                </ul>
            </li>    
        </ol>
<div id="ls">
    <ul id="list1">
        <li>Первый пункт первого списка</li> 
        <li>Второй пункт первого списка</li>
        <li>Третий пункт первого списка</li> 
    </ul>
    <ul id="list2">
        <li>Первый пункт второго списка</li> 
        <li>Второй пункт второго списка</li> 
        <li>Третий пункт второго списка</li> 
    </ul>
</div>        
    </body>
</html>
