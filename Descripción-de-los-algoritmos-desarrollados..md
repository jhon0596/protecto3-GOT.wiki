* **Algoritmo de Huffman:**
El algoritmo de Huffman se usa para la compresión o encriptación de datos mediante el estudio de la frecuencia de aparición de caracteres. Fue desarrollado por el norteamericano David Albert Huffman en 1952 mientras hacía el doctorado en el MIT. 
En el contexto de nuestro proyecto, este cumple un papel imporatante dado que, a la hora de guardar los datos en la base, estos datos primero seran comprimidos mediante Huffman codes y luego dichos Huffman codes son los que seran almacenados. Lo cual nos brindará un mayor ahorro de espacio en cuanto a almacenamiento.

Ejemplo:

public static int Compress(byte[] input, byte[] output, uint inputSize)
{
	Symbol[] sym = new Symbol[256];
	Symbol temp;
	BitStream stream = new BitStream();
	uint i, totalBytes, swaps, symbol;

	if (inputSize < 1)
		return 0;

	initBitstream(ref stream, output);
	histogram(input, sym, inputSize);
	makeTree(sym, ref stream);

	do
	{
		swaps = 0;

		for (i = 0; i < 255; ++i)
		{
			if (sym[i].Sym > sym[i + 1].Sym)
			{
				temp = sym[i];
				sym[i] = sym[i + 1];
				sym[i + 1] = temp;
				swaps = 1;
			}
		}
	} while (Convert.ToBoolean(swaps));

	for (i = 0; i < inputSize; ++i)
	{
		symbol = input[i];
		writeBits(ref stream, sym[symbol].Code, sym[symbol].Bits);
	}

	totalBytes = stream.Index;

	if (stream.BitPosition > 0)
	{
		++totalBytes;
	}

	return (int)totalBytes;
}

En el código anterior se realiza la compresión de la data enviada

***

* **Algoritmo MD5:**
MD5, por sus siglas en ingles Message Digest Algorithm 5. Es un algoritmo que se utiliza como una función de codificación o huella digital de un archivo o texto. Así, a la hora de descargar algún archivo como puede ser un instalador, el código generado por el algoritmo, que es también llamado hash, viene por decirlo de alguna forma “unido” al archivo. Un hash MD5 está formado por 32 caracteres hexadecimales y posee una codificación de 128 bits. De forma resumida, es un algoritmo que proporciona un código asociado a un archivo o un texto concretos.
En este caso, cuando el server recibe los cambios, y cuando ha terminado de procesarlos, retorna un id de commit al cliente generado con MD5. Lo que le brinda una mayor seguridad al cliente, dado que con el id generado puede identificar de una mejor forma cada uno de los comits que haya hecho y que todo esté en orden con el paso del tiempo o que no haya ninguna anomalia con respecto a cada commit.


