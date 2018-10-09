> This page is under construction

The Mud Designer project is a work-in-progress and not complete. The intent of the project is to provide a complete set of GUI based editing tools for creating and deploying your own Multi-User Dungeon (MUD) game server. Before the GUI can be built though, the engine must exist. This repository holds the source code for that engine.

The Mud Designer Engine is developed in C#, using Microsoft's .NET Core framework. It runs cross-platform to provide the largest deployment foot print. The Engine targets NetStandard 2.0.

The Engine was designed to give the maximum amount of flexibility in its usage. If you want to keep 90% of the Engine but replace the Weather system, you can do so. If you want to keep the Engine as-is but implement your own networking stack, you can do so. The engine provides an abstraction layer for all of it's core pieces which can be replaced.

## Components

The Engine defines a component as something that needs to be initialized, manage state and have it's destruction controlled. Components own the current state of the system it represents but do little else.

## Adapters
The Engine defines Adapters as something that can be attached to a Component and updated at a configurable interval. Components can have an unlimited number of Adapters. Each Adapter is dedicated to that specific component. This provides a large amount of flexibility as Components don't control engine logic, Adapters do. Adapters can be created that controls how the state and logic pipelines work. Adapters are what provide the ability to replace specific features of the engine without replacing the entire Component.

For example, you can replace how weather is updated by replacing the weather adapter, without having to replace any of the implemented weather components. Adapters should be created using the Single Responsibility Principle to provide the greatest amount of flexibility. It is much easier to replace small adapters, giving different behavior, than it is to replace an entire sub-system designed and implemented as a single Adapter.