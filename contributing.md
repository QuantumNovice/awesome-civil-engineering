---
title: Contributors
layout: template
filename: contributing.md
--- 

# Contributing

Thanks for helping improve Awesome Civil Engineering. The catalog data lives in
[`data/resources.json`](data/resources.json); `README.md` is generated and should
not be edited directly.

## Add or update a resource

1. Edit the appropriate section in `data/resources.json`. Each resource requires
   a `name`, `url`, and concise `description`.
2. Install the generator dependency with `python -m pip install -r requirements.txt`.
3. Run `python generate.py`.
4. Run `python generate.py --check` before opening a pull request.

The GitHub contributor list is maintained by
[`sync_contributors.py`](sync_contributors.py). To refresh it locally, run
`python sync_contributors.py`. The command also validates that the GitHub and
Reddit acknowledgements do not contain duplicate accounts.

Keep entries relevant to civil engineering practice, use the resource's canonical
HTTPS URL when one is available, and avoid promotional language.

## Notice for Contributors
- AI-assisted and AI-generated contributions are accepted, but must be clearly disclosed.
- Submissions must be substantive, relevant to civil engineering practice, and valuable to the community. No low-effort AI content or basic calculators/tools widely available online.
- All commits must be attributed to human contributors.
- Non-compliant contributions may be rejected or removed.

## Project contributors

### GitHub repository contributors

This list is pulled automatically from the repository's GitHub commit history.
Profiles already included in the manual acknowledgements are omitted here to
avoid duplicates.

<!-- github-contributors:start -->
- [@aclarembeau](https://github.com/aclarembeau)
- [@agordeev](https://github.com/agordeev)
- [@akrammarka9990-byte](https://github.com/akrammarka9990-byte)
- [@Ayberkrk](https://github.com/Ayberkrk)
- [@braedonsaunders](https://github.com/braedonsaunders)
- [@CatKingAC](https://github.com/CatKingAC)
- [@ChanMeng666](https://github.com/ChanMeng666)
- [@CodingCossack](https://github.com/CodingCossack)
- [@Edelvor](https://github.com/Edelvor)
- [@egmalt](https://github.com/egmalt)
- [@FerozBhai01](https://github.com/FerozBhai01)
- [@fishcoco-code](https://github.com/fishcoco-code)
- [@fluorolotus](https://github.com/fluorolotus)
- [@haoming-luo](https://github.com/haoming-luo)
- [@heimseiten](https://github.com/heimseiten)
- [@hmertkaramann](https://github.com/hmertkaramann)
- [@hygeoworks-admin](https://github.com/hygeoworks-admin)
- [@jac0161](https://github.com/jac0161)
- [@janvorisek](https://github.com/janvorisek)
- [@jimny2026a](https://github.com/jimny2026a)
- [@JohnRising](https://github.com/JohnRising)
- [@johnski9000](https://github.com/johnski9000)
- [@JointLIB](https://github.com/JointLIB)
- [@kevinwowo](https://github.com/kevinwowo)
- [@khaledsabae](https://github.com/khaledsabae)
- [@knayamclaw](https://github.com/knayamclaw)
- [@mantoufan](https://github.com/mantoufan)
- [@martymonero](https://github.com/martymonero)
- [@mathus1](https://github.com/mathus1)
- [@Neolutionist](https://github.com/Neolutionist)
- [@noormdgolam](https://github.com/noormdgolam)
- [@okendoken](https://github.com/okendoken)
- [@osama-ata](https://github.com/osama-ata)
- [@Pablogonza97](https://github.com/Pablogonza97)
- [@QuantumNovice](https://github.com/QuantumNovice)
- [@sabaazdn73](https://github.com/sabaazdn73)
- [@saguiitay](https://github.com/saguiitay)
- [@samtlyoung](https://github.com/samtlyoung)
- [@scorpion30](https://github.com/scorpion30)
- [@sharafutdinovdi](https://github.com/sharafutdinovdi)
- [@thomaspoliq](https://github.com/thomaspoliq)
- [@tjwnsdhfz](https://github.com/tjwnsdhfz)
- [@tommypurcell](https://github.com/tommypurcell)
- [@tonyzedginidze](https://github.com/tonyzedginidze)
- [@tossi15-a11y](https://github.com/tossi15-a11y)
- [@truedraftcad](https://github.com/truedraftcad)
- [@ultratechai](https://github.com/ultratechai)
- [@vynoriq](https://github.com/vynoriq)
- [@yvann-ba](https://github.com/yvann-ba)
- [@zizhu-ai](https://github.com/zizhu-ai)
- [@ztao0916](https://github.com/ztao0916)
<!-- github-contributors:end -->

### Additional GitHub acknowledgements

These entries are maintained manually for contributions that may not be linked
to a GitHub commit.

- https://github.com/datadrivenconstruction
- https://github.com/mgreminger
- https://github.com/stoffis-git
- https://github.com/nico1993nuscheler-cloud
- https://github.com/roughed
- https://github.com/xuhp630-bot
- https://github.com/riponcm
- https://github.com/BuildQuantities
- https://github.com/keenan-fullbleed
- https://github.com/Zeetox12345

### Reddit

- u/triangleman83
- u/Rich_Carpenter8695
- u/ruffroad715
- u/tonycocacola
- u/zschwheel
- u/the_flying_condor
- u/HWDstorm
- u/h_david
- u/redabhijit
- u/StLHokie
- u/carloselunicornio
- u/WigglySpaghetti
- u/ItsAlkron
- u/frankyseven
- u/Large-At2022
- u/alpaca-miles
- u/appalachianengineer
- u/wintercity00
- u/teleportingpantaloon
- u/SoftreeTech

<style>
mark{
    color:red;
}

hr{
    color:red;
    background-color:yellow;
    height: 2px; 
    border: 0;
}

hr:hover{
    background-color:gold;
}

body{
    background-color: #24292e;
    
}

ul {
    list-style-type: square;
    list-style: none;
    list-style-type: "🥂  ";
    font-size:1.1rem;
    
}


li:hover {
    content: "•";
    color: gold;
    transform: scale(1.02);
    
    
}

h2:hover {
    transform: scale(1.02);
    animation: color-change 1s infinite;
}

h3:hover {
    transform: scale(1.02);
    animation: color-change 1s infinite;
}

h1:hover{
    animation: wiggle 1s infinite;
}

h1{
    animation: float 6s ease-in-out infinite;
}
@keyframes color-change {
  0% { color: gold; }
  50% { color: yellow; }
  100% { color: gold; }
}

@keyframes wiggle {
  0% { transform: scale(1.02); }
  50% { transform: scale(1);}
  100% { transform: scale(1.02); }
}
@keyframes float {
  0% {
    transform: translatey(0px);
  }
  50% {
    transform: translatey(-10px);
  }
  100% {
    transform: translatey(0px);
  }
}
*{
  font-family: Arial, Helvetica, sans-serif;
  animation: color-change 1s infinite;
}
a{
    color:cyan; 
}
</style>
