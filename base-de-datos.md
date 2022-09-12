## Base de Datos

Herramientas:
* MySQL Workbench
* XAMP

## ERR
Modelo de entidad relación.

![ERR](https://i.imgur.com/spF1UlC.png)


## SQL
`-- --------------------------------------------------------
-- Host:                         127.0.0.1
-- Server version:               10.4.24-MariaDB - mariadb.org binary distribution
-- Server OS:                    Win64
-- HeidiSQL Version:             12.0.0.6468
-- --------------------------------------------------------

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET NAMES utf8 */;
/*!50503 SET NAMES utf8mb4 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;

-- Dumping data for table db_shopping_car.tbl_billing: ~0 rows (approximately)

-- Dumping data for table db_shopping_car.tbl_category: ~6 rows (approximately)
INSERT INTO `tbl_category` (`idtbl_category`, `category`) VALUES
	(1, 'RPG'),
	(2, 'Simulation'),
	(3, 'Sport'),
	(4, 'Action'),
	(5, 'Shooter'),
	(6, 'Fear');

-- Dumping data for table db_shopping_car.tbl_coupons: ~0 rows (approximately)

-- Dumping data for table db_shopping_car.tbl_plataform: ~9 rows (approximately)
INSERT INTO `tbl_plataform` (`idtbl_plataform`, `plataform`, `version`) VALUES
	(1, 'PlayStation', '4'),
	(2, 'PlayStation', '5'),
	(3, 'Xbox', 'one'),
	(4, 'Xbox', '360'),
	(5, 'Nes', '-'),
	(6, 'GameCube', 'Nintendo'),
	(7, 'Game Boy', 'Micro'),
	(8, 'Xbox', 'Serie X'),
	(9, 'PC', '-');

-- Dumping data for table db_shopping_car.tbl_product: ~4 rows (approximately)
INSERT INTO `tbl_product` (`idtbl_product`, `name_product`, `price_product`, `image`, `year`, `score`) VALUES
	(1, '  Spider-Man', '104190', 'https://blogdesuperheroes.es/wp-content/plugins/BdSGallery/BdSGaleria/95916.jpg', 2019, 0),
	(2, 'Days Gone', '90000', 'https://uvejuegos.com/img/caratulas/57109/days-gone-EU-provisional.jpg', 2020, NULL),
	(3, 'FIFA 20', '50000', 'https://esports.as.com/2019/06/21/fifa/FIFA_1256584366_192797_1024x1276.jpg', 2019, NULL),
	(4, 'Pubg Battlegrounds', '80000', 'https://uvejuegos.com/img/caratulas/59254/pubg.jpg', 2016, NULL);

-- Dumping data for table db_shopping_car.tbl_prod_cate: ~13 rows (approximately)
INSERT INTO `tbl_prod_cate` (`idtbl_prod_cate`, `tbl_product_idtbl_product`, `tbl_category_idtbl_category`, `tbl_plataform_idtbl_plataform`) VALUES
	(1, 1, 4, 2),
	(2, 1, 4, 9),
	(3, 1, 4, 8),
	(4, 1, 4, 4),
	(5, 2, 4, 1),
	(6, 2, 4, 2),
	(7, 2, 4, 9),
	(8, 3, 3, 1),
	(9, 3, 3, 8),
	(10, 3, 3, 9),
	(11, 4, 5, 9),
	(12, 4, 4, 9);

-- Dumping data for table db_shopping_car.tbl_store: ~0 rows (approximately)

/*!40103 SET TIME_ZONE=IFNULL(@OLD_TIME_ZONE, 'system') */;
/*!40101 SET SQL_MODE=IFNULL(@OLD_SQL_MODE, '') */;
/*!40014 SET FOREIGN_KEY_CHECKS=IFNULL(@OLD_FOREIGN_KEY_CHECKS, 1) */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40111 SET SQL_NOTES=IFNULL(@OLD_SQL_NOTES, 1) */;
`