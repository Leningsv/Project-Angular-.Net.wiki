Welcome to the Project-Angular-.Net wiki!

Content-type: application/json; charset=utf-8

**Customisar NavBar**
http://work.smarchal.com/twbscolor/css/1972b8b5bed9ecf0f1fbffbb1

**Date TimePicker**
https://github.com/atais/angular-eonasdan-datetimepicker

**Select**
Nuget ui-select  https://github.com/angular-ui/ui-select/tree/v0.19.5

**Select(Temas)**

https://github.com/angular-ui/ui-select/wiki/ui-select

**Validaciones**
http://plnkr.co/edit/ZAaObu?p=preview

**PopPup, Dialogos y Modales**
https://github.com/likeastore/ngDialog

**Tiempo**
https://github.com/urish/angular-moment

**Agular WebServices - Soap**
https://github.com/andrewmcgivery/angular-soap

**Coneccion Postgrest**
https://marketplace.visualstudio.com/items?itemName=RojanskyS.NpgsqlPostgreSQLIntegration

**Get Parameters from URL y Varios**
https://docs.angularjs.org/api/ng/service/$location

**block loading**
https://github.com/McNull/angular-block-ui
http://angular-block-ui.nullest.com/#!/examples/manual-blocking-examples

**AutoMapper C#**
https://dotnetcademy.net/Learn/2/Pages/2

** Serializacion y Referencia circular**
https://forums.asp.net/t/2057281.aspx?The+ObjectContent+1+type+failed+to+serialize+the+response+body+for+content+type+application+json+charset+utf+8+

           //Evito las referencias circulares al trabajar con Entity FrameWork         
            //config.Formatters.JsonFormatter.SerializerSettings.ReferenceLoopHandling = 
           Newtonsoft.Json.ReferenceLoopHandling.Serialize;
            //config.Formatters.JsonFormatter.SerializerSettings.PreserveReferencesHandling = 
            Newtonsoft.Json.PreserveReferencesHandling.Objects;
            //Serializacion
            var json = config.Formatters.JsonFormatter;
            json.SerializerSettings.PreserveReferencesHandling = Newtonsoft.Json.PreserveReferencesHandling.Objects;
            config.Formatters.Remove(config.Formatters.XmlFormatter);

**Nota:** importar al final el ccss para obtener resultados

**Instanciar objeto sin bindig AngularJS**
https://docs.angularjs.org/api/ng/function/angular.copy

**Oracle.Data.Access 64bits** https://www.nuget.org/packages/odp.net.x64/

**Angular $Http pasar valores sin modificar** `encodeURIComponent(data)`

**Angular Mensages Flotantes toaster:** https://github.com/Foxandxss/angular-toastr

**String a Number en la Vista (Angular):** https://docs.angularjs.org/error/ngModel/numfmt

**Asp.Net Token:** http://www.c-sharpcorner.com/UploadFile/ff2f08/token-based-authentication-using-Asp-Net-web-api-owin-and-i/ https://www.codeproject.com/Articles/1183150/Securing-ASP-NET-Web-API-using-Custom-Token-Based

**Tabla Angular js:** http://ng-table.com/#/pagination/demo-api

**Auditoria:** http://www.c-sharpcorner.com/UploadFile/36985e/implementing-audit-trails-using-Asp-Net-mvc-actionfilters/