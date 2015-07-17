Welcome to the doc set up sample project with symfony wiki!

### Set up symfony 
* Step 1 c:\> php -r "readfile('http://symfony.com/installer');" > symfony
* Step 2 c:\> move symfony c:\projects
* Step 3 c:\projects\> php symfony

### Create new project 
* c:\projects\> php symfony new blog
* Folow link http://symfony.com/doc/current/best_practices/creating-the-project.html

### Running the Symfony Application
* c:\projects\> php symfony new blog
* c:\projects\> cd blog
* c:\projects\blog\> php app/console server:run

Run link http://127.0.0.1:8000/app/example => Home page

###  Create controller 

```
// src/AppBundle/Controller/HelloController.php
namespace AppBundle\Controller;

use Symfony\Component\HttpFoundation\Response;

class HelloController
{
    public function indexAction($name)
    {
        return new Response('<html><body>Hello '.$name.'!</body></html>');
    }
}
```

### Creat new route 

```
show_name:
    path:     /show/{name}
    defaults: { _controller: 'AppBundle\Controller\HelloController::indexAction', ignoreAuth: true }
```
As a result, a URL like /show/havietduc will now properly match the show_name route with parameter $name
