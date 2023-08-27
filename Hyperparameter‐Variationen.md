<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Helvetica Neue'"><b>HP-Studies on V-Servers</b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px"><br></p>


Dataset | HP-Variation | Values | Instance | Status | Config
-- | -- | -- | -- | -- | --
KOWA | Layersize, Biases, 1D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF1 | Done on PhotopicEye | locallyConnected1D, relu, linear, MSE, 0, 256, 100000000, Adam, MSE & MSLogE
Automotive Typ1 | Layersize, Biases, 1D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF2 | Done on Muster5-Fein | locallyConnected1D, relu, linear, MSE, 0, 256, 100000000, Adam, MSE & MSLogE
Automotive Typ2 | Layersize, Biases, 1D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF3 | Done on Muster4-Fein; last 3 steps not computed due to memory leak | locallyConnected1D, relu, linear, MSE, 0, 256, 100000000, Adam, MSE & MSLogE
Automotive Typ3 | Layersize, Biases, 1D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF4 | Done on Muster4-Fein | locallyConnected1D, relu, linear, MSE, 0, 256, 100000000, Adam, MSE & MSLogE
KOWA | Layersize, Biases, 2D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF1 | Done on PhotopicEye | locallyConnected2D, relu, linear, MSE, 0, 256, 100000000, Adam, MSE & MSLogE
Automotive Typ1 | Layersize, Biases, 2D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF2 | Done on Muster5-Fein | locallyConnected2D, relu, linear, MSE, 0, 256, 100.000.000, Adam, MSE & MSLogE
Automotive Typ2 | Layersize, Biases, 2D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF3 | Done on Muster4-Fein | locallyConnected2D, relu, linear, MSE, 0, 256, 100000000, Adam, MSE & MSLogE
Automotive Typ3 | Layersize, Biases, 2D | 300, 400, 420, 441, 500, 600, both Bias enabled, disabled (24 NNs) | TF4 | Done on Muster4-Fein | locallyConnected2D, relu, linear, MSE, 0, 256, 100000000, Adam, MSE & MSLogE
KOWA | Optimal Structure, Metrics and Optimizer | MSE, MSLogE, SSIM, Frobenius, all Optimizers | TF1 | Running  on PhotopicEye | locallyConnected1D, relu, bias true, linear, bias true, Layersize 441; 10.000.000
Automotive Typ1 | Optimal Structure, Metrics and Optimizer | MSE, MSLogE, SSIM, Frobenius, areaMSE, all Optimizers | TF2 | Failed on Muster5-Fein (HDD memory space) | LocallyConnected1D, relu, bias true, linear, bias false; Layersize 600, 750, 900; 10.000.000
Automotive Typ2 | Optimal Structure, Metrics and Optimizer | MSE, MSLogE, SSIM, Frobenius, all Optimizers | TF3 | Running on Muster4-Fein | LocallyConnected1D, relu, bias true, linear, bias false; Layersize 600, 750, 900; 10.000.000
Automotive Typ3 | Optimal Structure, Metrics and Optimizer | MSE, MSLogE, SSIM, Frobenius, all Optimizers | TF4 | Running on Muster4-Fein | locallyConnected1D, relu, bias true, linear, bias true, Layersize 600, 750, 900; 10.000.000
KOWA | Optimal Structure, optimal metrics and optimisers, activations | Linear, Sigmoid, Relu, leakyRelu, both layers | TF1 |   |  
Automotive Typ1 | Optimal Structure, optimal metrics and optimisers, activations | Linear, Sigmoid, Relu, leakyRelu, both layers | TF2 |   |  
Automotive Typ2 | Optimal Structure, optimal metrics and optimisers, activations | Linear, Sigmoid, Relu, leakyRelu, both layers | TF3 |   |  
Automotive Typ3 | Optimal Structure, optimal metrics and optimisers, activations | Linear, Sigmoid, Relu, leakyRelu, both layers | TF4 |   |  


<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px"><br></p>
<ul style="list-style-type: circle">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Ggf. HP mit Layerzahl</li>
</ul>
<ul style="list-style-type: check">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">HP mit 1D/2D und allgemein Netztypen</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">HP mit Aktivierungsfunktionen<span class="Apple-converted-space">&nbsp;</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">HP mit Lernverfahren</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">HP mit Metriken<span class="Apple-converted-space">&nbsp;</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">HP mir Layergröße</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">HP mit Bias</li>
</ul>
<br class="Apple-interchange-newline">