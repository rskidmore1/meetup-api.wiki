1. In EC2 terminlal `$ symfony new meetup-api`
2. Create file `config/routes/attributes.yaml`
3. Add text: 
```
# config/routes/attributes.yaml
controllers:
    resource:
        path: ../../src/Controller/
        namespace: App\Controller
    type: attribute

kernel:
    resource: App\Kernel
    type: attribute
```
4. Add `src/Controller/BlogController.php` and add: 
```
<?php
// src/Controller/BlogController.php
namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Routing\Annotation\Route;
use Symfony\Component\HttpFoundation\Response;

class BlogController extends AbstractController
{
    #[Route('/blog', name: 'blog_list')]
    public function list(): Response
    {
       $response = new Response(
       'Content',
         Response::HTTP_OK,
        ['content-type' => 'text/html']
      );
      return $response;
    }
}
```
5. Add to `config/routes.yaml`: 
```
# config/routes.yaml
blog_list:
    path: /blog
    # the controller value has the format 'controller_class::method_name'
    controller: App\Controller\BlogController::list

    # if the action is implemented as the __invoke() method of the
    # controller class, you can skip the '::method_name' part:
    # controller: App\Controller\BlogController
```

Source: https://symfony.com/doc/current/routing.html