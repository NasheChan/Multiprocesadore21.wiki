```Imágenes```

[https://github.com/NasheChan/Multiprocesadore21/issues/1](https://github.com/NasheChan/Multiprocesadore21/issues/1)

```Código```

```Librerías```

#include <stdio.h>
#include <stdlib.h>

```Main, entrada y salida de imágenes```

int main()
{
    FILE *image, *outputImage, *lecturas;
    image = fopen("Totoro.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("Totoro2.bmp","wb");    //Imagen transformada
    
    long ancho;
    long alto;
    unsigned char r, g, b;               //Pixel
    unsigned char* ptr;
    int rojo[255]={0};
    int azul[255]={0};
    int verde[255]={0};
    int gray[255]={0};
    unsigned char xx[54];
    int count = 0;
    for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }

    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("largo img %li\n",alto);
    printf("ancho img %li\n",ancho);

    ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));
    
    while(!feof(image)){
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);
      azul[b]= azul[b]+1;
      verde[g]= verde[g]+1;
      rojo[r]= rojo[r]+1;
      unsigned char pixel = 0.21*r+0.72*g+0.07*b;
      gray[pixel]+=1;
      ptr[count] = pixel; //b
      ptr[count+1] = pixel; //g
      ptr[count+2] = pixel; //r
      count++;
    }                                     //Grises
   
    for (int i = 0; i<255; i++){
      printf("%d \n", gray[i]);
    }
    
    count = ancho;
    for (int i = 0; i < alto*ancho*3; ++i) {
      fputc(ptr[i+(count*3)+2], outputImage);
      fputc(ptr[i+(count*3)+1], outputImage);
      fputc(ptr[i+(count*3)], outputImage);
      count--;
      if (count == 0){
        count = ancho;
      }
    }

    free(ptr);
    fclose(image);
    fclose(outputImage);
    return 0;
}