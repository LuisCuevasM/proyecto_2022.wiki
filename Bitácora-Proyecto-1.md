En esta primera sesión nos enfocamos en programar lo necesario para en un futuro poder aplicar Imitation Learning a nuestro Duckiebot. Para ello creamos el código 'velocidades.py' el cual nos entrega las velocidades de nuestro robot en todo tiempo en un archivo de texto 
````
class Template(object):
	def __init__(self, args):
		super(Template, self).__init__()
		self.args = args
		self.sub = rospy.Subscriber("/duckiebot/joy" , Joy, self.callback)
		self.publi = rospy.Publisher("duckiebot/wheels_driver_node/car_cmd", Twist2DStamped, queue_size = "x")
		self.twist = Twist2DStamped()


	#def publicar(self, msg):
		#self.publi.publish(msg)

	def callback(self,msg):
		a = msg.buttons[1]
		y = msg.axes[1]
                x = msg.axes[0]
                z = msg.axes[3]
                lista = [y,x,z]
		print(y, x, z)
		self.twist.omega = z*-10
		self.twist.v = y 
		
		if a == 1:
			self.twist.omega = 0
			self.twist.v = 0 

		self.publi.publish(self.twist)
		
         	#Se genera un archivo de texto para guardar velocidades
        	archivo = open("vel.txt", "a") 		
         	archivo.write( str(y) +',' +str(x) +','+ str(z) + '\n' ) 
		archivo.close()
````
y además creamos fotometro.py que toma foto en cada instante.
````
class Template(object):
	def __init__(self, args):
		super(Template, self).__init__()
		self.args = args
		self.Sub_Cam = rospy.Subscriber("/duckiebot/camera_node/image/rect", Image, self.tomar_img)

	#def publicar(self, msg):
		#self.publi.publish(msg)

	def tomar_img(self, msg):
		bridge = CvBridge()
		image = bridge.imgmsg_to_cv2(msg, "bgr8") 
		#Se declara la carpeta donde se guardaran las imagenes (crear en la misma ruta que se encuentra recorder.py)
                path = 'duckietown/catkin_ws/src/desafios_2022/src'
                #Se escribe la imagen en la caperta del path
                cv2.imwrite("imagen.jpg", cv2.cvtColor(image, cv2.COLOR_RGB2BGR))
                #cv2.imwrite(os.path.join(path,"img{}.jpg".format(i)), cv2.cvtColor(image, cv2.COLOR_RGB2BGR))
````

Primera foto tomada por DuckieTesla:

![](https://raw.githubusercontent.com/LuisCuevasM/desafios_2022/main/src/fotos/BItacora.jpg)

Los siguientes pasos en el desarrollo del proyecto son terminar fotómetro.py para que saque fotos con la misma frecuencia que se guardan las velocidades. Y crear un archivo que etiquete las fotos  
