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

### Databases and Doctrine
http://symfony.com/doc/current/book/doctrine.html
Configuring the Database

Before you really begin, you'll need to configure your database connection information. By convention, this information is usually configured in an app/config/parameters.yml file:

```
# This file is auto-generated during the composer install
parameters:
    database_host: 127.0.0.1
    database_port: null
    database_name: symfony
    database_user: root
    database_password: null
    mailer_transport: smtp
    mailer_host: 127.0.0.1
    mailer_user: null
    mailer_password: null
    secret: 5e0938b623acbe55039f98707f106c7c93a93f4e
```

Example about create Product (Entity same like Model (laravel))

```
// src/AppBundle/Entity/Product.php
namespace AppBundle\Entity;

use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity
 * @ORM\Table(name="product")
 */
class Product
{
    /**
     * @ORM\Column(type="integer")
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    protected $id;

    /**
     * @ORM\Column(type="string", length=100)
     */
    protected $name;

    /**
     * @ORM\Column(type="decimal", scale=2)
     */
    protected $price;

    /**
     * @ORM\Column(type="text")
     */
    protected $description;
}
```

Generating Entity Getters and Setters in Symfony / Doctrine ORM
```
php app/console doctrine:generate:entities AppBundle:Product
```
Then, Entity Product auto add

```
/**
     * Set name
     *
     * @param string $name
     * @return Product
     */
    public function setName($name)
    {
        $this->name = $name;

        return $this;
    }

    /**
     * Get name
     *
     * @return string 
     */
    public function getName()
    {
        return $this->name;
    }
```

