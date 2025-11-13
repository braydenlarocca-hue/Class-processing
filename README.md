NAMEHEREs [] NAMEHEREs;
int numNAMEHEREs = 100;

void setup() {
  size (600, 600);
  NAMEHEREs = new NAMEHEREs [numNAMEHEREs];
  for (int i = 0; i<numNAMEHEREs; i++) {
    int randomx = int(random(10, width -10));
    int randomy = int(random(10, height -10));
    NAMEHEREs[i] = new NAMEHEREs(randomx, randomy);
  }
  numNAMEHEREs = 5;
}

void draw() {
  background(0);
  for (int i = 0; i<numNAMEHEREs; i++) {//This checks all the voids in a class
    NAMEHEREs[i].displayNAMEHEREs();
    NAMEHEREs[i].moveNAMEHEREs();
    NAMEHEREs[i].checkedges();
  }
}

class NAMEHEREs {
    int NAMEHEREsx; // These are the variables for the balls
  int NAMEHEREsy;
  int speedx;
  int speedy;

  NAMEHEREs(int tempNAMEHEREsx, int tempNAMEHEREsy) { // Constructor.  Gives all the variables a value
    NAMEHEREsx = tempNAMEHEREsx;
    NAMEHEREsy = tempNAMEHEREsy;
    speedx = 3;
    speedy = 4;
  }
  
  void displayNAMEHEREs() {//All this does is makes the balls
    fill(155);
    ellipse(NAMEHEREsx, NAMEHEREsy, 30, 30);
  }

  void moveNAMEHEREs() {//This moves the balls around the screen
    NAMEHEREsx = NAMEHEREsx + speedx;
    NAMEHEREsy = NAMEHEREsy + speedy;
  }

  void checkedges() {//This void checks if a ball hits the edge of the screen
    if ((NAMEHEREsx > width) || (NAMEHEREsx < 0)) {
      speedx = speedx * -1;
    }
    if ((NAMEHEREsy > height) || (NAMEHEREsy < 0)) {
      speedy = speedy * -1;
    }
  }
}

