Welcome to the WebCoos-Camera-Features wiki!

```mermaid
graph TD;
    root["/"] --> pycache["__pycache__/"];
    root --> github[".github/"];
    github --> workflows["workflows/"];
    workflows --> testsyml["tests.yml"];
    root --> gitignore[".gitignore"];
    root --> blueprints["blueprints/"];
    blueprints --> blueprintspycache["__pycache__/"];
    blueprints --> latestimagev1bp["latest_image_v1_bp.py"];
    root --> collecteddata["collected_data/"];
    root --> dockerfile["DockerFile"];
    root --> flaskapp["flask_app.py"];
    root --> license["LICENSE"];
    root --> models["Models/"];
    models --> yolo8["YOLO8 Classification/"];
    yolo8 --> allclasses["AllClasses.pt"];
    yolo8 --> cameralens["CameraLens/"];
    cameralens --> images["images/"];
    yolo8 --> convert["convert.py"];
    yolo8 --> main["main.py"];
    yolo8 --> runs["runs/"];
    yolo8 --> seaconditions["SeaConditions/"];
    yolo8 --> testmodel["testModel.py"];
    yolo8 --> testv2["testv2.pt"];
    yolo8 --> yolov8ncls["yolov8n-cls.pt"];
    yolo8 --> yolov8nobb["yolov8n-obb.pt"];
    root --> pages["pages/"];
    pages --> indexhtml["index.html"];
    root --> pythonscripts["python_scripts/"];
    pythonscripts --> latestimagev1["LatestImageV1/"];
    latestimagev1 --> latestimagev1pycache["__pycache__/"];
    latestimagev1 --> broadfilterv1["BroadFilterV1.pt"];
    root --> readme["README.md"];
    root --> requirements["requirements.txt"];
    root --> static["static/"];
    static --> styles["styles.css"];
    root --> tests["tests/"];
    tests --> testflaskapp["test_flask_app.py"];```