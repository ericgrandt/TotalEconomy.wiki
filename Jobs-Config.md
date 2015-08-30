## Default Config ##

	Lumberjack {
		break {
			leaves {
				expreward="1"
				pay=".01"
			}
			log {
				expreward="10"
				pay="1"
			}
		}
		place {
			sapling {
				expreward="1"
				pay="0.10"
			}
		}
		salary=20
	}
	Miner {
		break {
			"coal_ore" {
				expreward="5"
				pay="0.25"
			}
			"diamond_ore" {
				expreward="100"
				pay="25.00"
			}
			"emerald_ore" {
				expreward="50"
				pay="12.50"
			}
			"gold_ore" {
				expreward="40"
				pay="5.00"
			}
			"iron_ore" {
				expreward="10"
				pay="0.50"
			}
			"lapis_ore" {
				expreward="20"
				pay="4.00"
			}
			"quartz_ore" {
				expreward="5"
				pay="0.15"
			}
			"redstone_ore" {
				expreward="25"
				pay="2.00"
			}
		}
		salary=20
	}
	Unemployed {
		salary=20
	}
	jobs="Miner,Lumberjack"
	preventJobFarming=false
	salarydelay=5
