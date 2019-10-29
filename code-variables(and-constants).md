        
variables:

        var playerName = '';
        var difficulty = '';

        var gameStop = true;
        var gamePause = false;

        var gamePauseBackground = 0;
        var gameEndBackground = 0;
        var gameMenuBackground = 0;
        
        var scoreScreen = false;
        
        var restart = 30;
        
        //playerdata
        var playerXpos = 35;
        var playerYpos = 350;
        var playerSize = 50;
        var playerYspeed = 10;
        var playerXspeed = 10;
        var playerColor = '#39ff14';
        
        var playerStartPos = [40,250];//(x,y)
        var onetimer = true;
        //megaphone data
        var megaphoneXpos = 600;
        var megaphoneYpos = [100,250,400];
        var megaphoneSize = 70;
        // all the key codes
        const UP_KEY = 87;
        const DOWN_KEY = 83;
        const LEFT_KEY = 65;
        const RIGHT_KEY = 68;
        const RESTART_KEY = 82;
        const UP_ARROW_KEY = 38;
        const DOWN_ARROW_KEY = 40;
        const LEFT_ARROW_KEY = 37;
        const RIGHT_ARROW_KEY = 39;
        const ENTER_KEY = 13;
        const PAUSE_KEY = 80;
        var upKeyPressed = false;
        var downKeyPressed = false;
        var leftKeyPressed = false;
        var rightKeyPressed = false;
        var pauseKeyPressed = false;
        var restartKeyPressed = false;
        var enterKeyPressed = false;
        //pause menu configuration
        var singlePress = true;
        var pauseChanger = 1;
        //game stats
        var Invincability = 0;
        var lives = 1;
        var score = 0;
        var scoreIntervals = 4;
        var maxBullets = 0;
        
        var img = new Image();   // Create new img element
        var singleLoadImg = true;
        //background img
        var backgroundImg = new Image();   // Create new img element
        backgroundImg.src = "img/blue.jpg"
        //player img
        
        var bloonImg = new Image();
        bloonImg.src = "img/squareballoon2.png"
        
        var bloonImg2 = new Image();
        bloonImg2.src = "img/squareballoon3.png"
        
        var bloonImg3 = new Image();
        bloonImg3.src = "img/squareballoon4.png"
        //bullet img
        var bulletImg = new Image();
        bulletImg.src = "img/ball.png"
        
        var megaphoneImg = new Image();
        megaphoneImg.src = "img/megaphone3.png"
        //rope img
        var imgRope = new Image();
        imgRope.src = "img/rope2.png"
        var ropeSize = [20,0];//(width,length)
        var ropePos = [200,0];//(x,y)
        
        var playerColour = bloonImg;

        var bullets = [];
        
