 利用div 画空心箭头：
核心思想： 将箭头拆分成上面一个div，下面三个div

 ![image](https://user-images.githubusercontent.com/13990337/45196103-3e4a7500-b28d-11e8-8fdb-9237abb37960.png)

.b-arrow {
  position: relative;
  height: 80px;
  width: 60px;

 & .arrow {
     position: absolute;
     left: 8px;
     top: 8px;
     height: 43px;
     width: 43px;
     border-top: 3px solid red;
     border-left: 3px solid red;
     border-right: 3px solid transparent;
     border-bottom: 3px solid transparent;
     transform: rotate(45deg);
     -webkit-transform: rotate(45deg);
 }

 & .left {
     position: absolute;
     left: 0;
     top: 27px;
     width: 15px;
     height: 1px;
     border-left: 3px solid transparent;
     border-bottom: 3px solid red;
 }

 & .center {
     position: absolute;
     left: 15px;
     top: 27px;
     height: 50px;
     width: 30px;
     border-bottom: 3px solid red;
     border-right: 3px solid red;
     border-left: 3px solid red;
 }

 & .right {
     position: absolute;
     left: 45px;
     top: 27px;
     width: 15px;
     height: 1px;
     border-right: 3px solid transparent;
     border-bottom: 3px solid red;
 }
}


/*直角三角形*/

![image](https://user-images.githubusercontent.com/13990337/45196142-6934c900-b28d-11e8-84ab-0877bcc49595.png)

.a-triangle {
    position: relative;
    height: 50px;
    width: 100px;
    border-bottom: 3px solid red;
    border-top: 3px solid transparent;
    border-left: 3px solid transparent;
    border-right: 3px solid transparent;

    & .arrow {
        content: "";
        position: absolute;
        top: 11px;
        left: 11px;
        height: 71px;
        width: 71px;
        border-left: 3px solid red;
        border-top: 3px solid red;
        border-right: 3px solid transparent;
        border-bottom: 3px solid transparent;
        transform: rotate(45deg);
        -webkit-transform: rotate(45deg);
    }
}

/*等边三角形*/

![image](https://user-images.githubusercontent.com/13990337/45196225-d0527d80-b28d-11e8-9a5d-2a4b6262dc29.png)

.b-triangle {
    position: relative;
    border: 1px solid pink;
    height: 100px;
    width: 100px;
    border-bottom: 3px solid red;

    &::before {
        content: '';
        position: absolute;
        width: 111px;
        height: 111px;
        border-top: 3px solid red;
        transform: rotate(-63.44deg);
        transform-origin: top left;
        bottom: -114px;
        border-left: 3px solid transparent;
        border-right: 3px solid transparent;
        left: -1px;
    }

    &::after {
        content: '';
        position: absolute;
        width: 111px;
        height: 111px;
        left: 50px;
        top: -1px;
        border-left: 3px solid transparent;
        border-right: 3px solid transparent;
        border-top: 3px solid red;
        transform: rotate(63.44deg);
        transform-origin: top left;
    }
}