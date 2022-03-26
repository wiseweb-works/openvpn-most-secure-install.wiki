## Tab ve Boşluklar

Aktif olarak boşlukları çok kullanmıyoruz. Genelde soruları belirtirken iki noktadan sonra ve önce kullanıyoruz. Ayrıca noktalama işaretlerinden sonra özellikle de noktadan sonra bir boşluk bırakıyoruz. Onun dışında genel olarak Tab kullanıyoruz. Kod yazma işine aşina iseniz aşağı doğru içe doğru geçen merdiven gibi bir tarzda yazıldığından haberdarsınızdır. Genel olarak kullandığımız tarz aşağıdakiler gibidir.

## Fonksiyon içindeki if/else/elif/fi Durumları

```sh
function name() {
	if [[ ]]; then
		elif [[ ]]; then
      else
        ......
      fi
    fi
	fi
}
```

## case/esac Kullanımı

```sh
echo "Sorular....."
until [[ ]]; do
  read -rp "Seçenekler [1-3]: " -e -i 1 CHOICE
done
case $CHOICE in
1)
  CHOICE="Seçenek-1"
  ;;
2)
  CHOICE="Seçenek-2"
  ;;
3)
  CHOICE="Seçenek-3"
  ;;
esac
```
