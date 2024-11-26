
![image](https://user-images.githubusercontent.com/58069246/210954457-0d88ad41-e2f8-48a5-b327-5658ac10917d.png)

### flight time of an amateur solid-fuel rocket to reach **10 km (10,000 meters)** 
depends on various factors, including the rocket's thrust, total mass, drag, and aerodynamics. However, a typical amateur rocket capable of achieving this height might take **30 to 60 seconds** to reach apogee (the highest point in its trajectory). Here's a more detailed breakdown.

---

### **Factors Affecting Flight Time**

1. **Thrust and Burn Time**:
   - Typical solid rocket motors have a burn time between **1 to 4 seconds**.
   - The rocket keeps accelerating during the motor burn, reaching maximum velocity just after burnout.

2. **Coasting Phase**:
   - After burnout, the rocket enters a **coasting phase** (no thrust).
   - It continues upward, decelerating due to **gravity** and **drag**, until it reaches apogee.

3. **Aerodynamics**:
   - High-speed flight introduces significant drag.
   - Reducing drag with a sleek airframe can shorten the flight time.

4. **Mass**:
   - Heavier rockets require more thrust to achieve the same altitude, which could slow down the ascent.

---

### **Estimated Flight Profile for 10 km Altitude**

- **Acceleration phase (burnout)**: ~2 to 4 seconds
- **Coasting phase**: ~25 to 40 seconds
- **Total time to apogee**: ~30 to 60 seconds

---

### **Sample Calculation**

Assume:
- Average acceleration: **5 g** (49 m/s²)  
- Burn time: **3 seconds**  
- Velocity after burnout: \( 49 \times 3 = 147 \, \text{m/s} \)  
- Coasting phase: After 3 seconds, it will take an additional ~25-40 seconds to coast to 10 km due to deceleration from gravity and drag.

---

### **Real-World Example**
- **High-power amateur rockets**, such as those using commercial solid rocket motors (e.g., **Cesaroni or Aerotech motors**), often reach 10 km in **under a minute**.
- These rockets typically have peak velocities between **Mach 1.5 to Mach 3** (510 - 1020 m/s), depending on the motor used and the rocket’s aerodynamics.

---

### **Summary**

A well-designed amateur solid-fuel rocket can reach **10 km altitude in 30-60 seconds**, with a fast burn phase (2-4 seconds) followed by a coasting phase. The total flight time depends on thrust, aerodynamics, and mass but stays in this general range.
////////////////


## Specific impulse (Isp) 
is a measure of how efficiently a rocket engine uses its fuel to create thrust. It is directly proportional to the effective exhaust velocity of the engine, which is the speed at which the exhaust gases are expelled from the engine. A rocket engine with a higher specific impulse is more efficient, as it can generate the same amount of thrust using less fuel. This means that a rocket with a high specific impulse engine can more efficiently gain altitude and velocity.

In the case of a rocket engine operating in a vacuum, the actual exhaust velocity and the effective exhaust velocity are the same. However, for engines that operate in an atmospheric context, such as a jet engine, the effective exhaust velocity may be higher than the actual exhaust velocity due to the contribution of external air that is accelerated by the engine. Jet engines have a higher specific impulse than rocket engines because they breathe in external air for both combustion and bypass, while rocket engines only use their fuel for propulsion.

The units of specific impulse are distance per time, which can be thought of as a notional velocity. It is inversely proportional to specific fuel consumption (SFC), which is the amount of fuel used per unit of thrust per unit of time. The relationship between specific impulse and SFC can be expressed mathematically as: Isp = 1/(goSFC) for SFC in kg/(Ns) or Isp = 3600/SFC for SFC in lb/(lbf*hr).

The specific impulse of a rocket is a measure of how efficiently the engine uses its fuel to generate thrust. It is determined by the characteristics of the fuel and the design of the engine.

## Sugar and potassium nitrate 
(also known as saltpeter) can be used as a fuel for a rocket engine. In this case, the specific impulse of the rocket will depend on the ratio of sugar to potassium nitrate in the fuel mixture, as well as the design of the engine. Sugar and potassium nitrate have a relatively low specific impulse compared to other rocket fuels, such as hydrocarbons or solid rocket motors. This means that a rocket using sugar and potassium nitrate as fuel will require a larger mass of fuel to generate a given amount of thrust compared to a rocket using a more efficient fuel. It is worth noting that sugar and potassium nitrate are not typically used as the primary fuel for rockets, as they do not have the necessary energy density or performance characteristics. They are more commonly used as a fuel for small model rockets or as a component in hybrid rocket engines.

## eg
Let's say we have a small model rocket with a mass of 0.5 kg, and we want to calculate the specific impulse of its engine. The rocket has a thrust of 10 N and a burn time of 2 seconds. During this time, the engine consumes 0.1 kg of fuel.

To calculate the specific impulse, we first need to find the effective exhaust velocity of the engine. We can do this using the following equation:

```
Effective exhaust velocity = (Thrust * Burn time) / (Mass of rocket + Mass of fuel)
Plugging in the values from our example, we get:
Effective exhaust velocity = (10 N * 2 s) / (0.5 kg + 0.1 kg)
= 20 m/s
```

Now that we have the effective exhaust velocity, we can use it to calculate the specific impulse using the following equation:
```
Specific impulse = Effective exhaust velocity / Standard gravitational acceleration
Plugging in the values from our example, we get:
Specific impulse = 20 m/s / 9.81 m/s^2
= 2.04 seconds
```

So, the specific impulse of the engine in our example is 2.04 seconds. This means that the engine is able to generate a thrust of 1 N for 2.04 seconds using 1 kg of fuel.

To reach an altitude of 1 km, we will need to calculate the delta-v required to get there. Delta-v is a measure of the change in velocity that a rocket must undergo to reach a particular destination.
```
To calculate delta-v, we can use the following equation:
Delta-v = Isp * g * ln(M0 / Mf)
```

Where Isp is the specific impulse of the rocket's engine, g is the standard gravitational acceleration (9.81 m/s^2), M0 is the initial mass of the rocket (including fuel), and Mf is the final mass of the rocket (including fuel).

Let's say we have a small model rocket with a mass of 0.5 kg, and we want to calculate the delta-v required to reach an altitude of 1 km. The rocket has a specific impulse of 2.5 seconds and is carrying 0.1 kg of fuel.

Plugging these values into the equation, we get:
```
Delta-v = 2.5 s * 9.81 m/s^2 * ln(0.6 kg / 0.5 kg)
= 3.33 m/s
```
So, to reach an altitude of 1 km, our small model rocket will need to undergo a change in velocity of 3.33 m/s. This will require a certain amount of fuel, which can be calculated using the rocket's specific impulse and the desired delta-v.

To reach an altitude of 1000 m, the size of the rocket itself will not change. However, the amount of fuel required to reach this altitude will depend on the specific impulse of the rocket's engine and the desired change in velocity (delta-v).

The amount of fuel required can be calculated using the following equation:
```
Fuel required = (M0 - Mf) / (Isp * g)
```
Where M0 is the initial mass of the rocket (including fuel), Mf is the final mass of the rocket (including fuel), Isp is the specific impulse of the rocket's engine, and g is the standard gravitational acceleration (9.81 m/s^2).

For example, let's say we have a small model rocket with a mass of 0.5 kg, and we want to calculate the amount of fuel required to reach an altitude of 1000 m. The rocket has a specific impulse of 2.5 seconds and will require a delta-v of 3.33 m/s to reach this altitude.

Plugging these values into the equation, we get:
```
Fuel required = (0.5 kg - Mf) / (2.5 s * 9.81 m/s^2)
= (0.5 kg - Mf) / 24.53
```
To find the final mass of the rocket (Mf), we can rearrange the equation to solve for Mf:
```
Mf = M0 - (Fuel required * Isp * g)
```
Plugging in the values from our example, we get:
```
Mf = 0.5 kg - (Fuel required * 2.5 s * 9.81 m/s^2)
= 0.5 kg - (Fuel required * 24.53)
```
Solving for Fuel required, we get:
```
Fuel required = (0.5 kg - Mf) / 24.53
= (0.5 kg - Mf) / (2.5 s * 9.81 m/s^2)
Substituting the value for delta-v, we get:
Fuel required = 3.33 m/s / (2.5 s * 9.81 m/s^2)
= 0.013 kg
```
So, to reach an altitude of 1000 m, our small model rocket will need an additional 0.013 kg of fuel. This will increase the total mass of the rocket by 0.013 kg, but the size of the rocket itself will not change.

To calculate the optimal size and fuel requirements for a rocket to reach an altitude of 5 km, we will need to consider the specific impulse of the rocket's engine and the desired change in velocity (delta-v).

The amount of fuel required can be calculated using the following equation:
```
Fuel required = (M0 - Mf) / (Isp * g)
```
Where M0 is the initial mass of the rocket (including fuel), Mf is the final mass of the rocket (including fuel), Isp is the specific impulse of the rocket's engine, and g is the standard gravitational acceleration (9.81 m/s^2).

To find the optimal size for the rocket, we can start by assuming a certain size for the rocket and then solving for the required fuel using the above equation. We can then iterate on the size of the rocket until we find the optimal size that minimizes the amount of fuel required.

For example, let's say we want to find the optimal size for a rocket to reach an altitude of 5 km with a specific impulse of 2.5 seconds. We will assume a mass for the rocket and solve for the required fuel using the equation above. We can then iterate on the mass of the rocket until we find the optimal size.

If we start with a mass of 0.5 kg for the rocket, we can calculate the required fuel using the following equation:
```
Fuel required = (0.5 kg - Mf) / (2.5 s * 9.81 m/s^2)
```
To find the final mass of the rocket (Mf), we can rearrange the equation to solve for Mf:
```
Mf = M0 - (Fuel required * Isp * g)
Plugging in the values from our example, we get:
Mf = 0.5 kg - (Fuel required * 2.5 s * 9.81 m/s^2)
= 0.5 kg - (Fuel required * 24.53)
Solving for Fuel required, we get:
Fuel required = (0.5 kg - Mf) / 24.53
= (0.5 kg - Mf) / (2.5 s * 9.81 m/s^2)
```
To find the delta-v required to reach an altitude of 5 km, we can use the following equation:
```
Delta-v = Isp * g * ln(M0 / Mf)
Plugging in the values from our example, we get:
Delta-v = 2.5 s * 9.81 m/s^2 * ln(0.5 kg / Mf)
```
We can then iterate on the mass of the rocket until we find the optimal size that minimizes the amount of fuel required to reach a delta-v of 9.81 m/s.

Let's say we want to find the optimal size for a rocket to reach an altitude of 5 km with a specific impulse of 2.5 seconds and a desired delta-v of 9.81 m/s.

We can start by assuming a mass for the rocket and solving for the required fuel using the following equation:
```
Fuel required = (M0 - Mf) / (Isp * g)
```
Where M0 is the initial mass of the rocket (including fuel), Mf is the final mass of the rocket (including fuel), Isp is the specific impulse of the rocket's engine, and g is the standard gravitational acceleration (9.81 m/s^2).
```
Let's start with a mass of 0.5 kg for the rocket. Plugging these values into the equation, we get:
Fuel required = (0.5 kg - Mf) / (2.5 s * 9.81 m/s^2)
To find the final mass of the rocket (Mf), we can rearrange the equation to solve for Mf:
Mf = M0 - (Fuel required * Isp * g)
Plugging in the values from our example, we get:
Mf = 0.5 kg - (Fuel required * 2.5 s * 9.81 m/s^2)
= 0.5 kg - (Fuel required * 24.53)
Solving for Fuel required, we get:
Fuel required = (0.5 kg - Mf) / 24.53
= (0.5 kg - Mf) / (2.5 s * 9.81 m/s^2)
To find the delta-v required to reach an altitude of 5 km, we can use the following equation:
Delta-v = Isp * g * ln(M0 / Mf)
Plugging in the values from our example, we get:
Delta-v = 2.5 s * 9.81 m/s^2 * ln(0.5 kg / Mf)
= 9.81 m/s
```
We can see that with a mass of 0.5 kg for the rocket and a desired delta-v of 9.81 m/s, we are able to reach an altitude of 5 km.

We can then iterate on the mass of the rocket to see if we can find a smaller size that still meets our delta-v requirement. For example, if we decrease the mass of the rocket to 0.4 kg, the required fuel and delta-v will change as follows:
```
Fuel required = (0.4 kg - Mf) / (2.5 s * 9.81 m/s^2)
Mf = 0.4 kg - (Fuel required * 2.5 s * 9.81 m/s^2)
= 0.4 kg - (Fuel required * 24.53)
Fuel required = (0.4 kg - Mf) / 24.53
= (0.4 kg - Mf) / (2.5 s * 9.81 m/s^2)
Delta-v = 2.5 s * 9.81 m/s^2 * ln(0.4 kg / Mf)
= 9.81 m/s
```
We can see that even with a smaller mass for the rocket, we are still able to reach an altitude of 5 km with a delta-v of 9.81 m/s.

We can continue iterating


## rocket motor classification
- https://en.wikipedia.org/wiki/Model_rocket_motor_classification

## The best type of model rocket 
will depend on your specific needs and preferences. There are many different types of model rockets available, each with their own unique features and capabilities.

Here are a few factors to consider when choosing a model rocket:
- Size: Model rockets come in a range of sizes, from small, hand-held rockets to large, high-performance rockets. Consider the size of the rocket that best fits your needs.
- Skill level: Model rockets are available in a range of skill levels, from beginner to advanced. Consider your skill level and choose a rocket that is suitable for your experience.
- Type of propulsion: Model rockets can be powered by a variety of propulsion systems, including solid rocket motors, hybrid rocket motors, and liquid rocket engines. Consider the type of propulsion that best fits your needs and interests.
- Recovery system: Model rockets typically have a recovery system to allow them to return to the ground safely. Recovery systems can be simple, such as a parachute, or more complex, such as a glider. Consider the type of recovery system that best fits your needs and preferences.
- Cost: Model rockets can range in price from a few dollars to several hundred dollars or more. Consider your budget and choose a rocket that fits within your price range.

Ultimately, the best type of model rocket for you will depend on your specific needs and preferences. It may be helpful to do some research and talk to other model rocket enthusiasts to get a better idea of the options available and which type of rocket might be the best fit for you.


## gunpowder a good fuel ?
Gunpowder, also known as black powder, is a mixture of sulfur, charcoal, and potassium nitrate that has been used as a propellant for centuries. It is relatively simple to make and has a relatively low cost, which has made it a popular choice for use in small arms and artillery.

However, gunpowder is not a particularly efficient rocket fuel. It has a low specific impulse (a measure of how efficiently a rocket uses its fuel to generate thrust) compared to other rocket fuels, such as hydrocarbons or solid rocket motors. This means that a rocket using gunpowder as fuel will require a larger mass of fuel to generate a given amount of thrust compared to a rocket using a more efficient fuel.

Additionally, gunpowder is not a very stable fuel, and can be prone to spontaneous ignition or explosion. This makes it relatively unsafe to use in rockets, especially larger rockets that require a more stable fuel.

Overall, gunpowder is not a particularly good choice as a rocket fuel, due to its low specific impulse and relatively unstable nature. There are more efficient and safer fuels available for use in rocket engines.

## better fuel?
There are many different types of fuels that can be used in rocket engines, each with their own unique characteristics and performance capabilities. Some common rocket fuels include:
- Hydrocarbons: Hydrocarbons, such as kerosene and methane, are widely used as rocket fuels due to their high energy density and relatively low cost. They are commonly used as the primary fuel in liquid rocket engines.
- Solid rocket motors: Solid rocket motors use a solid fuel and an oxidizer (a substance that provides oxygen for the chemical reaction) to generate thrust. They are relatively simple and cheap to manufacture, and are commonly used in smaller rockets and missiles.
- Hybrid rocket motors: Hybrid rocket motors use a solid fuel and a liquid or gaseous oxidizer to generate thrust. They offer some of the benefits of both liquid and solid rocket engines, and are commonly used in small- to medium-sized rockets.
- Cryogenic fuels: Cryogenic fuels, such as liquid hydrogen and liquid oxygen, have extremely low boiling points and must be stored at extremely low temperatures. They have a very high specific impulse and are commonly used in larger rockets, but are more expensive and more difficult to handle than other rocket fuels.

The best fuel for a particular rocket will depend on the size and performance requirements of the rocket, as well as the specific characteristics of the fuel. Some fuels are more efficient than others, while others may be cheaper or easier to handle. It is important to carefully consider the trade-offs between different fuels to choose the one that best fits the needs of the particular rocket.

## sold fuel for model rocket, what fuel do i use ?
If you are looking for a solid fuel for a model rocket, there are a few options to consider.

One option is to use a commercially available solid rocket motor. These are pre-packaged units that contain a solid fuel and an oxidizer, and are designed for use in model rockets. They are relatively easy to use and provide a reliable and consistent source of thrust.

Another option is to make your own solid rocket fuel. There are a number of different recipes that can be used to make solid rocket fuel at home, using a variety of materials such as sugar, potassium nitrate, and other chemicals. However, it is important to be careful when handling these materials, as they can be potentially dangerous.

Overall, solid rocket motors are a good choice for model rockets due to their simplicity, reliability, and consistent performance. However, it is important to carefully follow the instructions and safety guidelines when using any type of rocket fuel.

## make my own, whats the best
If you are interested in making your own solid rocket fuel for a model rocket, there are a few different recipes you can use.
One common recipe uses sugar and potassium nitrate (also known as saltpeter) as the primary ingredients. To make this fuel, you will need the following materials:
- Sugar
- Potassium nitrate
- Water
- A saucepan
- A stirring spoon
- A thermometer
- A mold or container for the fuel

Here is a general recipe for making sugar-based rocket fuel:

- Combine equal parts sugar and potassium nitrate in the saucepan.
- Add a small amount of water (just enough to moisten the mixture) and stir until the ingredients are well combined.
- Heat the mixture over medium heat, stirring constantly, until it reaches a temperature of about 300-350 degrees Fahrenheit.
- Remove the mixture from the heat and allow it to cool slightly.
- Press the mixture into the mold or container, using a spoon or your hands to compact it tightly.
- Allow the fuel to cool and harden completely before using it in your rocket.

This recipe will make a small batch of rocket fuel that can be used in a small model rocket. You can adjust the quantities of the ingredients as needed to make more or less fuel.

It is important to be careful when handling any type of rocket fuel, as it can be potentially dangerous. Be sure to follow all safety guidelines and use appropriate protective gear when working with these materials.

## another recipe for making a solid rocket fuel at home:

Materials needed:
- Potassium nitrate
- Dextrin
- Water
- A saucepan
- A stirring spoon
- A mold or container for the fuel

Instructions:

- Combine equal parts potassium nitrate and dextrin in the saucepan.
- Add a small amount of water (just enough to moisten the mixture) and stir until the ingredients are well combined.
- Heat the mixture over medium heat, stirring constantly, until it reaches a temperature of about 300-350 degrees Fahrenheit.
- Remove the mixture from the heat and allow it to cool slightly.
- Press the mixture into the mold or container, using a spoon or your hands to compact it tightly.
- Allow the fuel to cool and harden completely before using it in your rocket.

This recipe will make a small batch of rocket fuel that can be used in a small model rocket. You can adjust the quantities of the ingredients as needed to make more or less fuel.

As with any rocket fuel, it is important to be careful when handling these materials and to follow all safety guidelines. Use appropriate protective gear and follow all instructions carefully to ensure a safe and successful launch.

## nother recipe for making a solid rocket fuel at home that is capable of lifting a heavier payload:

Materials needed:

- Potassium nitrate
- Polyvinyl alcohol (PVA)
- Water
- A saucepan
- A stirring spoon
- A mold or container for the fuel

Instructions:

- Combine equal parts potassium nitrate and PVA in the saucepan.
- Add a small amount of water (just enough to moisten the mixture) and stir until the ingredients are well combined.
- Heat the mixture over medium heat, stirring constantly, until it reaches a temperature of about 300-350 degrees Fahrenheit.
- Remove the mixture from the heat and allow it to cool slightly.
- Press the mixture into the mold or container, using a spoon or your hands to compact it tightly.
- Allow the fuel to cool and harden completely before using it in your rocket.

This recipe will make a small batch of rocket fuel that can be used in a small model rocket. You can adjust the quantities of the ingredients as needed to make more or less fuel.

PVA is a stronger and more flexible material than some of the other ingredients used in solid rocket fuel recipes, which may allow the fuel to lift a heavier payload. However, it is important to carefully consider the size and capabilities of your rocket and the payload you wish to lift to ensure that the fuel you choose is suitable for your needs.

As with any rocket fuel, it is important to be careful when handling these materials and to follow all safety guidelines. Use appropriate protective gear and follow all instructions carefully to ensure a safe and successful launch.

## nozzle 
To properly calculate the size of the nozzle needed for a DIY rocket fuel, a nozzle calculator should be used. The calculator should be provided with the burn rate, exhaust pressure, and type of fuel being used. The nozzle size can then be calculated using the following formula:
```Nozzle size (in) = (2*Burn rate (m/s)) / (Exhaust pressure (psi) * 0.000145038)```
The best way to calculate the size of a nozzle for a DIY rocket fuel is to use a nozzle calculator. This can be found online and allows you to input the necessary information about your fuel, such as the burn rate, exhaust pressure, and type of fuel. This will then calculate the size of the nozzle that is needed for your rocket. show a worked example

For example, let's say you are working with a rocket fuel that has a burn rate of 5 m/s, an exhaust pressure of 50 psi, and is a solid fuel. Using a nozzle calculator, you can enter this information and it will provide you with the size of the nozzle needed: 0.637 in. show the maths

This calculation is performed using the following formula:
```
Nozzle size (in) = (2*Burn rate (m/s)) / (Exhaust pressure (psi) * 0.000145038)
Plugging in the information from the example, we get:
Nozzle size (in) = (2*5 m/s) / (50 psi * 0.000145038)
Nozzle size (in) = 0.637 in.
```

- https://www.omnicalculator.com/physics/rocket-thrust

///////////////////
 
 
## Electric solid propellants START-CONTROL-STOP-REPEAT

"Electric solid propellants (ESPs) are a family of high performance plastisol solid propellants that can be ignited and throttled by the application of electric current. Unlike conventional rocket motor propellants that are difficult to control and extinguish, ESPs can be ignited reliably at precise intervals and durations. It requires no moving parts and the propellant is insensitive to flames or electrical sparks.[wiki 36]"

"In this research project, the focus was on developing high-performance families of solid propellants that are capable of being used in Insensitive Munitions (IM) and are easy to manufacture using environmentally-friendly processes and ingredients. The researchers created "igniterless" electric solid propellant (ESP) rocket motors that use inert metal electrodes for ignition rather than pyrotechnic systems. These motors were demonstrated at a 1-inch diameter scale and showed good performance in fast cook-off Insensitive Munitions tests. The researchers also conducted static tests of 200 lbf thrust class ESP motors that were ignited using an electrical initiation system without pyrotechnics. In addition, the researchers developed formulations for minimum signature propellants and reduced-signature propellants that contain boron, which are undergoing qualification testing for potential use in defense and commercial applications."

Electric solid propellants (ESPs) are a promising option for use in high-temperature environments because of their stability under such conditions. However, the chemistry of ESPs can change at high temperatures, which can affect their performance and safety. By using a computer model to simulate the thermochemistry of ESPs at high temperatures, researchers were able to predict how the chemistry of the solid propellant changes as it is vaporized. They found that the high-performance ESP has a higher enthalpy at high temperatures compared to traditional Teflon material, which could lead to "frozen flow losses" where energy is stored internally in the gas instead of being used to accelerate it and generate thrust. This understanding could help improve the performance and efficiency of ESPs in high-temperature environments like ablation pulsed plasma thrusters, as well as potentially other solid propellant applications such as pyrotechnics or laser ablation.

## ESP chemistry
Hydroxylammonium nitrate (HAN) is an inorganic compound that is a salt derived from hydroxylamine and nitric acid. It is a hygroscopic solid, which means it absorbs moisture from the air. HAN is unstable due to the presence of both a reducing agent (the hydroxylammonium cation) and an oxidizer (the nitrate anion). This makes it similar to ammonium nitrate, which is also unstable. HAN is usually handled as an aqueous solution, which is corrosive, toxic, and potentially carcinogenic. Solid HAN is also unstable, especially in the presence of metal salts.

HAN has the potential to be used as a rocket propellant, either in monopropellant or bipropellant form. It has been suggested that HAN-based propellants could be a good choice for "green" rocket missions, as they offer 50% higher performance for a given propellant tank compared to hydrazine (insanely toxic). "What happens if you touch hydrazine? Symptoms of acute (short-term) exposure to high levels of hydrazine may include irritation of the eyes, nose, and throat, dizziness, headache, nausea, pulmonary edema, seizures, and coma in humans. Acute exposure can also damage the liver, kidneys, and central nervous system in humans. Hydrazine and its derivatives have neurotoxic properties and because of their reducing capabilities, even small amounts of hydrazine can cause soft tissue injury, pulmonary injury, seizures, coma, and death." 

## Alternative to hydrazine 
- is GEM made by DSSB, (G63-1)
- High Performance Green Propulsion (HPGP) fuel that is based on ammonium dinitrimide.
- https://github.com/SteveJustin1963/tec-Rockets/blob/main/docs/Werling_JPC_Paper_2017_26.07.2017.pdf





Best is HIPEP = HAN + Poly(vinyl alcohol) (PVOH, PVA, or PVAl) made by DSSB in Reno USA.

The production of electric solid propellants (ESPs) is likely to be a specialized process that requires specific equipment and expertise. To make ESPs, the ingredients (hydroxyl ammonium nitrate and polyvinyl alcohol) are first weighed and mixed together in the appropriate ratio to form a plastisol. The mixture is then shaped and cured into the desired form, which could be a solid block, a granulated powder, or some other shape depending on the intended use.

The exact process for shaping and curing the ESP will depend on the specific formulation and the equipment being used. For example, the mixture may be pressed into a mold, extruded through a die, or poured into a tray to set. Once the ESP has been shaped and cured, it is ready for use as a rocket propellant.

It is worth noting that the production of ESPs is likely to be a complex and specialized process that requires specific equipment and expertise. The materials required to make ESPs are also not widely available and may require an ATF (Alcohol, Tobacco, and Firearms) license to purchase. There is only one company in the world that produces ESPs, called DSSB, based in Reno. As such, it is not something that can be easily done by the average individual. For now.




## preparation of hydroxylamine nitrate (HAN) 
https://github.com/SteveJustin1963/tec-Rockets/blob/main/docs/WO2017033071A1.pdf



## Ref
- https://en.wikipedia.org/wiki/Solid-propellant_rocket
- https://www.youtube.com/watch?v=eHRyv7ARb5M&ab_channel=Integza
- https://en.wikipedia.org/wiki/Hydroxylammonium_nitrate
- https://en.wikipedia.org/wiki/Polyvinyl_alcohol
- 


\\\\\\\\\\\\\\\\

Electric Solid Propellants (ESPs) are a class of high-performance plastisol propellants that can be ignited and controlled through the application of an electric current. Unlike traditional propellants, ESPs can be reliably ignited at precise intervals and durations, without the need for moving parts, and are insensitive to flames or electrical sparks. 

Research has focused on developing ESPs suitable for Insensitive Munitions (IM) that are environmentally friendly and easy to manufacture. Innovations include "igniterless" ESP rocket motors that utilize inert metal electrodes for ignition instead of pyrotechnic systems. These motors have been demonstrated at a 1-inch diameter scale, showing good performance in fast cook-off IM tests. Additionally, static tests of 200 lbf thrust class ESP motors have been conducted, ignited using electrical initiation systems without pyrotechnics. Formulations for minimum signature propellants containing boron are also undergoing qualification testing for potential defense and commercial applications.

ESPs are being explored for high-temperature applications due to their stability under such conditions. However, their chemistry can change at elevated temperatures, affecting performance and safety. Simulations of ESP thermochemistry at high temperatures have shown that high-performance ESPs possess higher enthalpy compared to traditional materials like Teflon. This can lead to "frozen flow losses," where energy is stored internally in the gas rather than being used for thrust. Understanding these changes is crucial for improving ESP performance in applications such as ablation pulsed plasma thrusters, pyrotechnics, or laser ablation. 

Hydroxylammonium nitrate (HAN) is an inorganic compound derived from hydroxylamine and nitric acid. It is a hygroscopic solid, meaning it absorbs moisture from the air, and is unstable due to the presence of both a reducing agent (the hydroxylammonium cation) and an oxidizer (the nitrate anion). This instability is similar to that of ammonium nitrate. HAN is typically handled as an aqueous solution, which is corrosive and toxic. Solid HAN is also unstable, especially in the presence of metal salts. 

HAN-based propellants are considered potential "green" alternatives to traditional propellants like hydrazine, offering higher performance and reduced toxicity. For instance, a new composition of HAN-based solution containing ammonium nitrate, methanol, and water has been developed as a monopropellant for reaction control systems, providing a 20% higher specific impulse and 1.4 times higher density compared to hydrazine, along with a lower freezing point and toxicity. 

The production of ESPs involves mixing ingredients such as hydroxylammonium nitrate and polyvinyl alcohol to form a plastisol, which is then shaped and cured into the desired form. This process requires specialized equipment and expertise, and the materials may not be widely available. Currently, companies like Digital Solid State Propulsion (DSSP) in Reno, USA, are known producers of ESPs. 

In summary, ESPs represent a significant advancement in propulsion technology, offering controllable ignition and improved safety. Ongoing research aims to enhance their performance and applicability in various high-temperature environments. 

/////////////////





