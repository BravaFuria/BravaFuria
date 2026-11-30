<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=4e85d3&height=120&section=header"/>

  <img src="assets/heading.svg" alt="brava-logo"/>
  
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&pause=1000&color=4e85d3&center=true&vcenter=true&random=false&width=940&lines=%20%20%20%20%20Software+Developer;%20%20%20%20%20Data+Science;%20%20%20%20%20System+Analysis;%20%20%20%20%20Linux+Enthusiast;%20%20%20%20%20I+Love+Problem+Solving+proving+math+equations+etc;%20%20%20%20%20my+role+on+a+professional+group+would+be+as+support+I+like+to+teach+and+help;%20%20%20%20%20That's+me;" alt="Typing SVG"/>
</div>

```go
package main

type Competences struct {
	Primary         []string
	Secondary       []string
	SecretTechnique string
}

type Shusui struct {
	CharacterClass  string
	Title           string
	CurrentStudying string
	CurrentMissions []string
	Competences     Competences
}

func main() {
	brava := Brava {
		CharacterClass:  "Fullstack",
		Title:           "Innovator",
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

	Printf("Brava's Profile Info:\n")
	Printf("Class: %s\n", brava.CharacterClass)
	Printf("Title: %s\n", brava.Title)
	Printf("Currently studying: %s\n", brava.CurrentStudying)
	Println("Current missions:")
	for _, mission := range brava.CurrentMissions {
		Printf("- %s\n", mission)
	}
	Println("Competences:")
	Println("  Primary skills:", brava.Competences.Primary)
	Println("  Secondary skills:", brava.Competences.Secondary)
	Printf("  Secret Technique: %s\n", brava.Competences.SecretTechnique)
}
```

### Tech Stack
<div align="center" style="display: flex; flex-wrap: wrap; justify-content: center; gap: 15px;">
  <img src="https://skillicons.dev/icons?i=linux,bash,neovim,go,lua,python,typescript,react,angular,tailwind,html,css&theme=dark" alt="Tech Stack"/>
</div>

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=4e85d3&height=120&section=footer"/>
</div>
