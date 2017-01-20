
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


# Window Version UI

## WindowUI.java
```
package org.uengine.edu.oop.soc.ui;

import org.uengine.edu.oop.soc.framework.Logic;
import org.uengine.edu.oop.soc.framework.UI;

import javax.swing.*;
import java.awt.*;

/**
 * Created by uengine on 2017. 1. 20..
 */
public class WindowUI extends UI{

    public WindowUI(Logic logic) {
        super(logic);
    }

    @Override
    public void doUI() {
        JFrame jFrame = new JFrame();
        jFrame.setTitle(getClass().getName());

        JLabel label = new JLabel();
        label.setText("결과는 " + getLogic().doLogic());

        jFrame.setLayout(new BorderLayout());
        jFrame.add(label);
        jFrame.setSize(100,100);
        jFrame.setVisible(true);


    }
}

```

## App.java will be:

```
        UI ui = new WindowUI(new Logic(new DB()));

        ui.doUI();
```


# Constructor-less version

Remove the constructors of Logic and UI class for dynamic class loading
```
public class Logic {

    DB db;
        public DB getDb() {
            return db;
        }
        public void setDb(DB db) {
            this.db = db;
        }

    public String doLogic() {
        Object result = getDb().save();

        return result.toString();
    }


}

public class UI {

    private Logic logic;
        public Logic getLogic() {
            return logic;
        }
        public void setLogic(Logic logic) {
            this.logic = logic;
        }

    public void doUI() {
        System.out.println("결과값은 " + getLogic().doLogic() + "입니다.");
    }


}

```

and change the App.java to set the dependencies by setter not the constructor.
```
    public static void main(String... args){

        //UI ui = new UI(new Logic(new DB()));

        UI ui = new WindowUI();
        Logic logic = new Logic();
        DB db = new DB();

        logic.setDb(db);
        ui.setLogic(logic);

        ui.doUI();

    }
```