En esta primera sesión nos enfocamos en programar lo necesario para en un futuro poder aplicar Imitation Learning a nuestro Duckiebot. Para ello creamos el código 'fotometro.py' el cual nos entrega las velocidades de nuestro robot en todo tiempo en un archivo de texto y además toma foto en cada instante.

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
