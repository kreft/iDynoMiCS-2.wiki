## Agent relaxation

Mechanical relaxation can be enabled with default parameters by adding the following code snippet to your spatial compartment.

```xml
<process name="agentRelax" class="AgentRelaxation" />
```

In scenarios with extra small or extra large agents, you will likely also want to set 
___maxAgentOverlap___. This setting determines the maximum amount of agent overlap for a scenario to be considered to be relaxed.

```xml
<process name="agentRelax" class="AgentRelaxation" >
    <aspect name="maxAgentOverlap" class="Double" value="0.1 [um]" />
</process>
```

### Using different relaxation methods

In order to change the relaxation method, ___relaxationMethod___ can be set to either ___EULER___ (default), ___HEUN___, or ___SHOVE___. 

| Method   | Description   |
|----------|:--------------|
| EULER (default)   | Mechanical relaxation using forward euler steps | 
| HEUN     | Mechanical relaxation using Heun's method (second order Runga-Kutta |  
| SHOVE    | Resolve agent overlap using a shoving algorithm similar to the algorithm used in iDynoMiCS 1  | 

Note that the ___SHOVE___ method works significantly different from the others. It was implemented to make it easier to reproduce older agent based models. Many older models implement shoving algorithms.

The ___shoveFactor___ can be set to control how coarseness of the  ___SHOVE___ method. Note that 1 is the smallest allowed factor ( 1 < ___shoveFactor___ ). Larger values will typically result in sparser biofilms and more mixing.

```xml
<process name="agentRelax" class="AgentRelaxation" >
    <aspect name="relaxationMethod" class="String" value="SHOVE" />
    <aspect name="maxAgentOverlap" class="Double" value="0.1 [um]" />
    <aspect name="shoveFactor" class="Double" value="1.25" />
</process>
```