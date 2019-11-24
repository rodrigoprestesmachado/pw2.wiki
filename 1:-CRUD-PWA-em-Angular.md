# Configurações iniciais do projeto

- Para executar os comandos abaixo, é necessário instalar o [Angular - CLI](https://cli.angular.io). O CLI é um pacote [npm](https://www.npmjs.com) do [nodes](https://nodejs.org), assim, incialmente temos que ter na nossa máquina o nodejs e o npm instalador. 

Para instalação do [Angular - CLI](https://cli.angular.io), por favor, acesse o site 

- Para criar uma aplicação de CRUD (_create_, _read_, _update_ e _delete_) PWA (_Progressive Web Application_) em Angular, inicialmente temos que criar uma aplicação com o comando:

  `ng new`

 > **Nota:**  O comando ng new realizar algumas perguntas como: nome do projeto, se você deseja ou não adicionar o módulo de rotas e que tipo de estilização você deseja suportar. Assim, o projeto de exemplo recebeu o nome de angular-crud, foi adicionado o módulo de rotas e também estilização em CSS.

* Para adicionar suporte ao PWA em um projeto angular:
  
  `ng add @angular/pwa`

* Para criar o componente de interface chamado “crud”:

  `ng generate component crud`

> **Nota:** O componente estará localizado em: `angular-crud/src/app/crud`

* Para fazer com que o componente de interface crud responda na URL / (raiz do projeto) do projeto, adicione os seguintes trechos de código no arquivo:

  `angular-crud/src/app/app.module.tsapp.module.ts`

   - Importe RouterModule:

     `import { RouterModule, Routes } from "@angular/router";`

   - Adicione uma rota para o componente de interface crud:
 
     `const appRoutes: Routes = [{ path: "", component: CrudComponent }];`

   - Importe as rotas ao projeto:
```typescript
@NgModule({
  declarations: [AppComponent, CrudComponent],
  imports: [
    BrowserModule,
    AppRoutingModule,
    RouterModule.forRoot(
      appRoutes,
      { enableTracing: false } // <-- debugging purposes only
    ),
    ServiceWorkerModule.register("ngsw-worker.js", {
      enabled: environment.production
    })
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

- Para você ver apenas o código do component de interface crud, deixe apenas as _tags_ `<router-outlet></router-outlet>` no arquivo `angular-crud/src/app/app.component.html`.

- Logo, execute `ng serve` para compilar e colocar a sua aplicação para rodar no servidor local na porta 4200: `http://localhost:4200`