## About

This is a 2004 university project coded in C++ and Qt 3.0.

## Purpose

Digital circuits design and VHDL generation

## Usage example

Create a new project, and add an empty model to it.

![New project](https://sites.google.com/site/davidyuste/_/rsrc/1299580554552/workshop/IEScreenshot01.png?height=456&width=640)

![New model](https://sites.google.com/site/davidyuste/_/rsrc/1299580606542/workshop/IEScreenshot02.png?height=456&width=640)

Select some Inputs and Outputs and place them on the schematic. Rename them.

![Create inputs](https://sites.google.com/site/davidyuste/_/rsrc/1299580621182/workshop/IEScreenshot03.png?height=456&width=640)

![Rename inputs](https://sites.google.com/site/davidyuste/_/rsrc/1299580637654/workshop/IEScreenshot04.png?height=456&width=640)

Place and fit components.

![Place components](https://sites.google.com/site/davidyuste/_/rsrc/1299580660854/workshop/IEScreenshot05.png?height=456&width=640)

Connect everything with wires and burn the project into VHDL

![Wire components](https://sites.google.com/site/davidyuste/_/rsrc/1299580864937/workshop/IEScreenshot06.png?height=456&width=640)

![Burn VHDL](https://sites.google.com/site/davidyuste/_/rsrc/1299580686574/workshop/IEScreenshot07.png?height=456&width=640)

Resulting VHDL:

`    
    ENTITY Model01 IS
        PORT( A_I : OUT BIT; B_I : OUT BIT; F_O : IN BIT);
    END Model01;

    ARCHITECTURE estructural OF Model01 IS
      COMPONENT INV
          PORT( O : OUT BIT; I : IN BIT);
      END COMPONENT;

      COMPONENT AND2
          PORT( C : OUT BIT; I0 : IN BIT; I1 : IN BIT);
      END COMPONENT;

      COMPONENT OR2
          PORT( O : OUT BIT; I0 : IN BIT; I1 : IN BIT);
      END COMPONENT;

      SIGNAL WireLine13, WireLine16, WireLine17, WireLine19: BIT;

      BEGIN
          INV7 : INV PORT MAP( );
          INV8 : INV PORT MAP( WireLine16, A_I);
          AND29 : AND2 PORT MAP( WireLine17, A_I, WireLine13);
          AND210 : AND2 PORT MAP( WireLine19, WireLine16, B_I);
          OR211 : OR2 PORT MAP( F_O, WireLine17, WireLine19);
          INV6 : INV PORT MAP( WireLine13, B_I);
    END estructural;
`
