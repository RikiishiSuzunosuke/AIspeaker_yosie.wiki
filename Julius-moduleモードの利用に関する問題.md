yosie.shにJulius_python.pyを組み込む際に直面した問題  
まず、シェルスクリプト変数に代入するにはprint出力する必要がある。  
そのために、プログラム呼び出し時に実行されるjulius.run()をprintさせたが、一回出力すると処理が終わってしまう。  
julius_python.py単体では動く。  
おまけに、julius.run()自体が中でwhileループしている。  
Julius_python.pyをyosie.shの中のwhileに入れると、何度もsocketを呼び出すことになる。  
理想は、一回socketを呼び出し。  
その後、音声から出力内容を判断して出力処理を、yosie.shに組み込む。