# Gradle 批量添加依懒

```gradle
dependencies {
    def isStandalone = false
    ArrayList<String> libraries = new ArrayList()       //依懒插件
    ArrayList<Project> projects = new ArrayList()       //依懒工程
    ArrayList<ConfigurableFileCollection> files = new ArrayList()   //依懒Jar文件
    ArrayList<ConfigurableFileTree> fileTrees = new ArrayList()     //依懒Jar文件树

    libraries.add('com.android.support:appcompat-v7:23.2.1')
    libraries.add('com.android.support:design:23.2.1')
    
    files.add(fileTree(dir: 'libs', include: ['*.jar']))
    testCompile 'junit:junit:4.12'
    //compile 'com.android.support:appcompat-v7:23.2.1'
    if (isStandalone) {
        for (int i = 0; i < libraries.size(); i++) {
            compile libraries.get(i)
        }
        for (int i = 0; i < projects.size(); i++) {
            compile projects.get(i)
        }
        for (int i = 0; i < files.size(); i++) {
            compile files.get(i)
        }
        for (int i = 0; i < fileTrees.size(); i++) {
            compile fileTrees.get(i)
        }
    }else {
        for (int i = 0; i < libraries.size(); i++) {
            provided libraries.get(i)
        }
        for (int i = 0; i < projects.size(); i++) {
            provided projects.get(i)
        }
        for (int i = 0; i < files.size(); i++) {
            provided files.get(i)
        }
        for (int i = 0; i < fileTrees.size(); i++) {
            provided fileTrees.get(i)
        }
    }
}
```