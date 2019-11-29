```
import sys
sys.path.append('..') 
try:
    import RPi.GPIO as GPIO
    import AIO
except:
    print('no RPi.GPIO and AIO')

import time
#import datetime
from pyqtgraph.Qt import QtCore, QtGui
import pyqtgraph as pg
from gui import mainwindow
import os
from os.path import join,basename
import numpy as np

TEST = False#True

class Reader(QtCore.QThread):
    """ Read data from ports """    
    taskFinished = QtCore.pyqtSignal(object)
    passresult = QtCore.pyqtSignal(object)
    
    def __init__(self):
        QtCore.QThread.__init__(self)
        self.data = []
        
    def read_signal(self):
        """ """
        print('ok')
        
        if TEST:
            import random
            for i in range(100):
                self.data.append(random.random()*10)
                if i%10 == 0:
                    print(i)
                    self.passresult.emit(np.array(self.data))
                    self.data = []
                    
                time.sleep(0.05)
                
            self.taskFinished.emit('ab')
            return 
        
        aio = AIO.AIO_32_0RA_IRC(0x49, 0x3e)
        #GPIO.setmode(GPIO.BCM)
        #GPIO.setup(17, GPIO.OUT)
        
        i = 0
        while True:
            voltage = aio.analog_read_volt(0, aio.DataRate.DR_860SPS)
            self.data.append(voltage)
            i += 1
            if i%20 == 0:
                #print(i)
                self.passresult.emit(np.array(self.data))
                self.data = []
            #self.value1_bw.setText(txt)
            #print(voltage)
#            self.value_plot.setData(
#                #x=self.data,
#                y=self.data
#            )
            
        GPIO.cleanup()
        

class Logger(QtGui.QMainWindow,mainwindow.Ui_MainWindow):

    def __init__(self):
        super(self.__class__,self).__init__()
        self.setupUi(self)        
        self.connectactions()
        
        self.data = np.array([])
        self.value_plot = self.p1.plot(pen = '#6ac600')
        self.flag = False

    def connectactions(self):
        """ Connections """
        self.btn_start.clicked.connect(self.start)
        self.btn_stop.clicked.connect(self.stop)
       
    def start(self):
        self.flag = True
        
        self.thread = QtCore.QThread()
        self.reader_worker = Reader()
        self.reader_worker.moveToThread(self.thread)
        
        self.thread.started.connect(self.reader_worker.read_signal)
        self.reader_worker.taskFinished.connect(self._onReaderDone)
        self.reader_worker.passresult.connect(self._onDataUpdate)
        
        # Start thread
        self.thread.start()

    def _onReaderDone(self):
        """ """
        print('Reader is done')
        
        
    def _onDataUpdate(self,res):
        """ """        
        self.data = np.concatenate((self.data,res))
        
        self.value_plot.setData(
            y = self.data
        )
        txt = """<font size = 6 color = "#d1451b">{:.2f}</font>""".format(
            res[-1] 
        )
        self.value1_bw.setText(txt)
        
        
    def stop(self):
        self.flag = False

if __name__ == '__main__':
    import ctypes
    myappid = 'mycompany.myproduct.subproduct.version' # arbitrary string
    try:
        ctypes.windll.shell32.SetCurrentProcessExplicitAppUserModelID(myappid)
    except:
        pass
    import sys
    app = QtGui.QApplication(sys.argv)
    #app.setWindowIcon(QtGui.QIcon('icons/echelle.png'))    
    win = Logger()
    win.show()
    sys.exit(app.exec_())        

```