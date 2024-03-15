Welcome to the WebCoos-Camera-Features wiki!

```mermaid
graph TB;
    root["root/"];
    root --- dockerfile["DockerFile"];
    root --- github[".github/workflows/"];
    github --- testsyml["tests.yml"];
    root3["root/"] --- tests["tests/"];
    
    testsyml -. test dir location .-> tests;
    root === flaskapp["flask_app.py"];
    root === blueprints["blueprints/"];
    blueprints -.- routes["(page routes here)"];
 
    root === pythonscripts["python_scripts/"];
    pythonscripts -.- activeModels["*Active model locations*"];

    activeModels -. data output .-> collecteddata;
    root2["root/"] --- collecteddata["collected_data/"];

    root --- models["Models/"];
    root --- pages["pages/"];
    root --- static["static/"];
    pages -.- htmlcss;
    static -.- htmlcss["*Webpage Interface*"];

    models -.- devModels["*Model development folder*"];