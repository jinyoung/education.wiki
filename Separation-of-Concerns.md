
## App.java
```
package org.uengine.edu.oop.soc.framework;

/**
 * Created by uengine on 2017. 1. 20..
 */
public class App {

    public static void main(String... args){

        UI ui = new UI(new Logic(new DB()));

        ui.doUI();

    }
}
```

## UI.java
```
package org.uengine.edu.oop.soc.framework;

/**
 * Created by uengine on 2017. 1. 20..
 */
public class UI {

    private Logic logic;
        public Logic getLogic() {
            return logic;
        }
        public void setLogic(Logic logic) {
            this.logic = logic;
        }

    public UI(Logic logic) {
        setLogic(logic);
    }

    public void doUI() {
        System.out.println("결과값은 " + getLogic().doLogic() + "입니다.");
    }


}
```

## Logic.java
```
package org.uengine.edu.oop.soc.framework;

import java.util.Properties;

/**
 * Created by uengine on 2017. 1. 20..
 */
public class Logic {

    DB db;
        public DB getDb() {
            return db;
        }
        public void setDb(DB db) {
            this.db = db;
        }


    public Logic(DB db) {
        setDb(db);
    }

    public String doLogic() {
        Object result = getDb().save();

        return result.toString();
    }


}

```

## DB.java
```
package org.uengine.edu.oop.soc.framework;

/**
 * Created by uengine on 2017. 1. 20..
 */
public class DB {
    public Object save() {
        System.out.println("저장완료됨.");
        return "1000 만원";
    }
}

```