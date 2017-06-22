````
-- Server Side -- 

Class Sniper {
    int x;
    int y;
    int ay;  // acceleration for jump
    string state;  // idle, walk, sniping, jump, die

    function gravity();
}

Class NPC extends Sniper {
    int dest {x:?, y:?};
    int restTime;
    int snipingTime;
}

Class Player extends Sniper {
    string state; // shoot
}

Class map {
    ?
}

Class Bullet {
    int x;
    int y;
    float angle;
    int speed;
    int time;
}

-- Client Side --

Class Sniper {
    int x;
    int y;
    int ay; // acceleration for jump
    int state;  // idle, walk, sniping, jump, die
    int motion;
    int dir;
}

Class Player extends Sniper {
    function shoot();
}

Class NPC extends Sniper {
}

Class map {
    ?
}

Class Bullet {
    int x;
    int y;
    float angle;
    int speed;
    int time;
}

