Welcome to the WebCoos-Camera-Features wiki!

```mermaid
graph TB;
    root["root/"];
    root --- models["Models/"];
    models -.- devModels["*Model development folder*"];
    root --- dockerfile["DockerFile"];
    root --- AssistingCode["Assisting Code/"] 

    root === flaskapp["flask_app/"];
    flaskapp === app["app/"];
    app === blueprints["blueprints/"];
    blueprints -.- routes["(page routes here)"];
 
    app === production_models["production_models/"];

    
    app --- pages["pages/"];
    app --- static["static/"];
    pages -.- htmlcss;
    static -.- htmlcss["*Webpage Interface*"];

    