Déclaration d'un objet permettant l'accès aux méthodes du robot : 

RobotController Robot = new RobotController();

***


Connexion au robot par le port ethernet : 

Robot.Connect("192.168.1.1");
***


Création d'une trajectoire cartésienne : 

List<CartesianPosition> Trajectoire = new List<CartesianPosition>();
for (int i = 1; i <= 100; i++)
{

	Trajectoire.Add(new CartesianPosition
	{
		X = i + Robot.GetCurrentPosition().X,
		Y = i + Robot.GetCurrentPosition().Y,
		Z = i + Robot.GetCurrentPosition().Z,
		A = 0 + Robot.GetCurrentPosition().A,
		B = 0 + Robot.GetCurrentPosition().B,
		C = 0 + Robot.GetCurrentPosition().C

	});
}

***

Lancement de la trajectoire dans le robot : 

Robot.PlayTrajectory(Trajectoire);
***


Début d'un mouvement relatif : 

Robot.StartRelativeMovement();
***

Création d'un vecteur cartésien sur lequel le robot va baser ses déplacements jusqu'à interruption : 

CartesianPosition Test = new CartesianPosition
{

	X = -1,
	Y = 0,
	Z = 0,
	A = 0,
	B = 0,
	C = 0
};

***
Lancement du mouvement : 

Robot.SetRelativeMovement(Test);
***

Puis on stoppe le mouvement après 2secondes : 

System.Threading.Thread.Sleep(2000);
Robot.StopRelativeMovement();

***