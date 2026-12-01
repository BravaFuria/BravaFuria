<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=4e85d3&height=120&section=header"/>

  <img src="assets/heading.svg" alt="brava-logo"/>
  
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&pause=1200&color=4e85d3&center=true&vcenter=true&random=false&width=940&lines=Software+Developer;Full-Stack+Development;Python+%7C+Java+%7C+JavaScript+%7C+TypeScript;Linux+%26+Windows+Environments;Networking+%26+Systems+Analysis;CI%2FCD+%7C+GitHub+Actions;React+%7C+Angular+%7C+Tailwind+CSS;Clean+Code+%26+Software+Engineering;IT+Governance+%26+Project+Management;Fluent+English+%7C+Collaborative+Mindset;Patient+Mentor+%26+Problem+Solver;Always+Learning%2C+Always+Building" alt="Typing SVG" />
</div>

```go
package main

import "fmt"

type Competences struct {
	Primary         []string
	Secondary       []string
	SecretTechnique string
}

type Brava struct {
	CharacterClass  string
	Title           string
	CurrentStudying string
	CurrentMissions []string
	Competences     Competences
}

func main() {
	brava := Brava{
		CharacterClass:  "Fullstack",
		Title:           "Smooth Operator",
		CurrentStudying: "DevOps",
		CurrentMissions: []string{
			"Digital Design Illustrations",
			"Webpages, network",
		},
		Competences: Competences{
			Primary:         []string{"Python", "Lua", "Java", "Golang"},
			Secondary:       []string{"HTML", "CSS", "TS", "Kotlin"},
			SecretTechnique: "No mouse required for this Neovim user",
		},
	}

	fmt.Println("Brava's Profile Info:")
	fmt.Printf("Class: %s\n", brava.CharacterClass)
	fmt.Printf("Title: %s\n", brava.Title)
	fmt.Printf("Currently studying: %s\n", brava.CurrentStudying)

	fmt.Println("Current missions:")
	for _, mission := range brava.CurrentMissions {
		fmt.Printf("- %s\n", mission)
	}

	fmt.Println("Competences:")
	fmt.Println("Primary skills:", brava.Competences.Primary)
	fmt.Println("Secondary skills:", brava.Competences.Secondary)
	fmt.Printf("Secret Technique: %s\n", brava.Competences.SecretTechnique)
}
```

### Tech Stack
<div align="center" style="display: flex; flex-wrap: wrap; justify-content: center; gap: 15px;">
  <img src="https://skillicons.dev/icons?i=linux,bash,neovim,go,lua,python,typescript,react,angular,tailwind,html,css&theme=dark" alt="Tech Stack"/>
</div>

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=4e85d3&height=120&section=footer"/>
</div>
