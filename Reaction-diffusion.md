## Reaction diffusion

To add (Bio)chemical reactions and diffusion to your simulation several components are required. 

### Solutes
The first component is one (or multiple) solute(s). Solutes can be added to any compartment by adding a solutes XML node:

```xml
<solutes>
	<solute name="carbon_source" concentration="1.0 [mg/l]" defaultDiffusivity="2000.0 [um+2/s]" />
	<solute name="oxygen" concentration="8.74 [mg/l]" defaultDiffusivity="2000.0 [um+2/s]" />
</solutes>
```

Here basic properties of the solutes such as their name (initial) concentrations and diffusivity are defined. 

### Reactions
The second component we need is something that facilitates a (bio)chemical reaction. We can define reactions for each agent or agent species by adding a reactions aspect

```xml
<aspect name="reactions" class="InstantiableList"> 
	<list nodeLabel="reaction" entryClass="RegularReaction">
		<reaction name="growth">
			<expression value="mass*mumax* (carbon_source/(carbon_source+Ks))* ((oxygen/(oxygen+Kox))">
				<constant name="Ks" value="2.4[g/m+3]" /> 
				<constant name="Kox" value="0.6[g/m+3]" />
				<constant name="mumax" value="2.05[d-1]" />  
			</expression>
			<stoichiometric component="mass" coefficient="1.0" />
			<stoichiometric component="oxygen" coefficient="-18.0" />
			<stoichiometric component="carbon_source" coefficient="-4.2" />
		</reaction> 
	</list>
</aspect>
```

The reactions node holds a list of reactions the agent(s) can perform. The expression node defines the reaction rate and can be written as an arithmetic expression incorporating local solute concentrations (carbon_source, oxygen), aspects of the agent (mass), or constants (Ks, Kox, mumax) defined specifically for this reaction. Make sure you keep identical spelling and capitalization for each value or variable.

The stoichiometric nodes define how much of any given component (local solute or agent property) is consumed or produced in the reaction. In the example above 18 units of oxygen and 4.2 units of carbon_source are consumed per unit of (bio)mass produced.

### Reaction and diffusion process managers
Finally a process manager needs to be added to the compartment to facilitate the reactions and diffusion. For well mixed compartments such as chemostats and (fed)batch reactors, the chemostat solver can be added:

```xml
<process name="solveChemostat" class="ChemostatSolver" />
```

In case of spatial compartments the PDE wrapper can be added:

```xml
<process name="PDEWrapper" class="PDEWrapper"  />
```

While these process managers should work as expected with any additional input arguments, their behavior can be changed by providing additional input.

```xml
<process name="solveChemostat" class="ChemostatSolver" >
	<aspect name="solver" class="String" value="heun" />
	<aspect name="hMax" class="Double" value="0.1" />
	<aspect name="tolerance" value="1.0E-6" />
	<aspect name="soluteNames" class="String[]" value="carbon_source" />
</process>
```

By default, the chemostat solver solves for all solutes it encounters. The solver aspect allows the user to specify what ODE solver should be used, hMax defines the maximum step size of the solver, and tolerance defines the solver tolerance. Finally, the soluteNames aspect specifies which solutes should be handled by this process manager and thus excludes the other solutes. You may choose to do this if you want those solutes to be managed by a different process manager or if you want them to remain unchanged throughout the simulation. 
