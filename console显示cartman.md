```
  -function showCartman() {
    var location = window.location;
    var cartman = location.origin + location.pathname + 'source/images/cartman.jpg';
    console.log('%c', 'padding: 76px 115px; line-height: 152px; background-image: url("' + cartman + '"); background-size: 100%; background-repeat: no-repeat; background-position: center center;');
  } ();
```